# Overview

There are 2 promoter systems today:

1. An internal promotion process promotes (copies) images from
   gcr.io/k8s-image-staging to k8s.gcr.io (which redirects to
   gcr.io/google-containers)
2. An OSS promotion process promotes images from various staging repos to
   gcr.io/k8s-artifacts-prod

Both processes work in a declarative manner: the promoter reads from a manifest
file (YAML) describing which images should be copied over, and the promoter
performs the copy. Modifications to the promoter manifest is done internally for
the internal promoter, and publicly for the OSS one ([on
Github][oss-promoter-manifest]), via pull requests.

The goal is to shut down the internal promotion process which requires Googler
approvals, and replace it with the OSS promotion process. As part of this
switch, all of the images in gcr.io/google-containers would have to be migrated
over to gcr.io/k8s-artifacts-prod.

## Life of a Promoter Manifest PR

1. When a PR against the OSS promoter [manifests][oss-promoter-manifest] is
   created, a [pull-k8sio-cip][pull-k8sio-cip] [Prow][prow-job]
   [job][pull-k8sio-cip-def] runs and performs a dry run to detect what new
   images will be promoted.
2. When the PR is merged, the [post-k8sio-cip][post-k8sio-cip]
   [job][post-k8sio-cip-def] runs to perform the actual promotion (not dry run).

As a sanity check, a [ci-k8sio-cip][ci-k8sio-cip] [job][ci-k8sio-cip-def] runs
daily. This job is like post-k8sio-cip, except that it runs every day regardless
of whether there was a PR merge.

# Remaining Tasks

There are 2 areas that need to be addressed before the switch from the internal
to the OSS promoter can be done:

1. backups
2. auditing

These are addressed below.

## Backups

Design doc: https://docs.google.com/document/d/1od5y-Z2xP9mVmg2Yztnv-GQ7D-orj9HsTmeVvNHkzzA/edit#heading=h.fvtprlh40nl2
(Must be a member of kubernetes-wg-k8s-infra@googlegroups.com to see/comment).

The key idea is to store backups prefixed by timestamp into a single backup GCR
(named [gcr.io/k8s-artifacts-prod-bak][backup-gcr-name]), and to let GCR do the
de-duping of data (to make the backup operations fast and to also reduce storage
costs).

It was decided that the backups should be very simple. To this end, [this
PR](https://github.com/kubernetes/k8s.io/pull/377) was created (and merged!). It would most
likely run periodically on Prow [as another trusted job][backup-prow-job] (it
would need write creds to the backup registry, independent of the write creds to
gcr.io/k8s-artifacts-prod). This [backup Prow job PR][backup-prow-job] is currently under review.

UPDATE: The backup Prow job under review has been reverted because the trusted cluster that it runs on cannot run arbitrary Docker images (by design). And so a new version of the backup script has been submitted for review [here](https://github.com/kubernetes/k8s.io/pull/470). This version does not use the gcrane Docker image, and instead just builds gcrane (which takes a few seconds).

The backups would get triggered every hour. To restore a backup, images would be
copied over from the backup GCR (for a known-good timestamp) to the prod
registry by a human who has prod write access (to gcr.io/k8s-artifacts-prod),
using the [gcrane][gcrane] utility.

The backup scripts/jobs should be tested against the following GCRs:
- gcr.io/k8s-gcr-backup-test-prod (images could be seeded here to mimic production)
- gcr.io/k8s-gcr-backup-test-prod-bak (images should be backed up here, using the [backup script][backup-script-pr])

A test needs to be created in order to test the backups, using the above repositories as a test environment. A simple test might be:

0. Wipe gcr.io/k8s-gcr-backup-test-prod-bak (this could use gcrane or use the image deletion function we have in the image promoter library (would require writing a Go binary)).
1. Seed gcr.io/k8s-gcr-backup-test-prod with up to 100 images selected at random from gcr.io/k8s-artifacts-prod (k8s-artifacts-prod is not that heavy yet so it has less than 100 images). It might make sense to just have 100 known-interesting images (covering edge cases such as manifest lists, Windows images, etc) and to seed these once.
2. Run backup script to copy all of gcr.io/k8s-gcr-backup-test-prod into gcr.io/k8s-gcr-backup-test-prod-bak.
3. Check that all of the backed-up images in the backup have a corresponding *matching* entry in gcr.io/k8s-gcr-backup-test-prod.

## Auditing

Design doc: https://docs.google.com/document/d/1LElgTfYB8ZdTsbmESk7Q1lhLaiHVXENwoEL-MHaFwNQ/edit?usp=sharing
(Must be a member of kubernetes-wg-k8s-infra@googlegroups.com to see/comment).

The key idea is to listen to all changes to GCR as they occur. At a high level,
this auditing process would:

1. listen to [Cloud Pub/Sub][pubsub] events emitted by gcr.io/k8s-artifacts-prod
   for state changes (new images, modified images, etc)
2. audit the state change (Pub/Sub message) against the [promoter
   manifests][oss-promoter-manifest]
3. alert humans (Slack or some other paging mechanism) if there is a problem

It was decided that this auditing mechanism would only alert humans and not try
to resolve issues on its own.

The current state of this is the tracking bug [here][auditing-bug]. A WIP
[branch][auditing-wip-branch] exists, where the idea is to add a thin HTTP
wrapper around the existing [OSS promoter][oss-promoter], and then [run it in
Cloud Run][auditing-implementation].

# Other

For additional context, check the REAME.md: (https://github.com/kubernetes-sigs/k8s-container-image-promoter#container-image-promoter)

The [e2e tests][cip-e2e] for the promoter itself run in the following projects:
- k8s-cip-test-prod
- k8s-staging-cip-test

[oss-promoter]:https://github.com/kubernetes-sigs/k8s-container-image-promoter
[oss-promoter-manifest]:https://github.com/kubernetes/k8s.io/tree/master/k8s.gcr.io/manifests
[pull-k8sio-cip]:https://prow.k8s.io/?job=pull-k8sio-cip
[pull-k8sio-cip-def]:https://github.com/kubernetes/test-infra/blob/73c68cf1c824a05073b9cb7a37b77d7b7ac6ccc8/config/jobs/kubernetes/sig-release/cip/container-image-promoter.yaml#L4
[prow-job]:https://github.com/kubernetes/test-infra/blob/master/prow/jobs.md
[post-k8sio-cip]:https://prow.k8s.io/?job=post-k8sio-cip
[post-k8sio-cip-def]:https://github.com/kubernetes/test-infra/blob/73c68cf1c824a05073b9cb7a37b77d7b7ac6ccc8/config/jobs/kubernetes/test-infra/test-infra-trusted.yaml#L808
[ci-k8sio-cip]:https://prow.k8s.io/?job=ci-k8sio-cip
[ci-k8sio-cip-def]:https://github.com/kubernetes/test-infra/blob/73c68cf1c824a05073b9cb7a37b77d7b7ac6ccc8/config/jobs/kubernetes/test-infra/test-infra-trusted.yaml#L1194
[backup-prow-job]:https://github.com/kubernetes/test-infra/pull/14904
[gcrane]:https://github.com/google/go-containerregistry/blob/master/cmd/gcrane/README.md
[backup-gcr-name]:https://github.com/kubernetes/k8s.io/pull/376
[backup-script-pr]:https://github.com/kubernetes/k8s.io/pull/377
[pubsub]:https://cloud.google.com/pubsub/
[auditing-bug]:https://github.com/kubernetes/k8s.io/issues/394
[auditing-wip-branch]:https://github.com/listx/k8s-container-image-promoter/commit/418e22c44ceb83a000109835e239618badde67a8
[auditing-implementation]:https://github.com/kubernetes/k8s.io/issues/394#issuecomment-546140122
[cip-e2e]:https://github.com/kubernetes-sigs/k8s-container-image-promoter/tree/master/test-e2e
