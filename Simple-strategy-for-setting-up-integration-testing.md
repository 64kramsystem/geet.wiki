## Introduction

This document shows how to easily setup integration testing (or anything similar).

## Example target

Setup an integration test for testing the creation of a PR.

## Example procedure

[as reference, use `spec/integration/create_pr.rb`]

Instantiate `repository` using the `:location` parameter, pointing it to a real repository in the disk:

    let(:repository) { Geet::Git::Repository.new(ENV.fetch('GITHUB_API_TOKEN'), location: '/path/to/testrepo') }

Prepare service execution in the test, along with the VCR call:

    VCR.use_cassette("create_pr") do
      described_class.new.execute(repository, 'Title', 'Description')
    end

Now execute the test; this will create a real PR. Now remove the `:location` and add the stubs to the test:

    let(:repository) { Geet::Git::Repository.new(ENV.fetch('GITHUB_API_TOKEN')) }
    ...
    allow(repository).to receive(:current_branch).and_return('mybranch1')
    allow(repository).to receive(:remote).with('origin').and_return('git@github.com:saveriomiroddi/testrepo')

And finally add all the expectations.

## Strategy explanation

Since it may be tricky to getting the stubbing and the expectations right (in particular, mistakes will cause real service calls) using a real repository will make creation of a VCR cassette immediate, so that it's easier to tweak (or write) the remainder of the test.