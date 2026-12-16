# Case study: Upgrading a live Rails app from 4 to 7

## Summary

At PropertyPistol, I upgraded a production Ruby on Rails application from Rails 4 to Rails 7, one major version at a time, in 2 months, while new feature work continued. I raised RSpec coverage from low to about 80% before the upgrade, and the release went live with no bugs reported.

## The problem and my role

The app ran on Rails 4 and Ruby 2.4, both past end of life, so it no longer got security fixes and blocked newer gems.

- **App size:** 20+ models and 15+ gems.
- **Unsupported gems:** several gems had no versions for newer Rails.
- **Low test coverage:** there was little RSpec coverage to catch breakages.
- **Live product:** feature delivery on the Rails 4 app could not stop during the upgrade.

I did the upgrade as the individual contributor, from planning to release.

## Approach

1. **Tests first:** wrote RSpec specs myself until coverage reached about 80%, so every upgrade step could be checked.
2. **One version at a time:** Rails 4 → 5 → 6 → 7, fixing deprecations and running the full suite at each step.
3. **Gems:** upgraded each gem to a supported version, or replaced gems that had no support for newer Rails.
4. **Ruby:** upgraded Ruby from 2.4 along with the Rails steps.
5. **Parallel feature work:** new features kept shipping on the Rails 4 app, so I migrated each one into the upgrade branch as it landed.

## Results

| Area | Before | After |
| --- | --- | --- |
| Rails version | 4 | 7 |
| Ruby version | 2.4 | Newer supported version |
| RSpec coverage | Low | About 80% |
| Bugs after release | n/a | None reported |
| Duration | n/a | 2 months, with feature work running |

## Tech stack

Ruby on Rails 4 to 7, Ruby, RSpec, Bundler, PostgreSQL.