# marco-ios-builder

A minimal CI helper repository.

It contains a single GitHub Actions workflow that builds an iOS IPA from a private
source repository and publishes the result back to that private repository's releases.

No application source code is stored here. All artifacts are published to a private
repository, not to this one.

## Usage

1. Actions -> iOS Build Runner -> Run workflow
2. Pick the source branch (default `tyymovie`)
3. The IPA lands in the private repository's Releases page
