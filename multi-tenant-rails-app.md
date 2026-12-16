# Case study: Merging 10+ client apps into one multi-tenant Rails app

Dec 16, 2026 · @rahul k

## Summary

At PropertyPistol, I architected and led the move of 10+ separate client deployments (each with its own code copy and database) into one multi-tenant Ruby on Rails application with one codebase and one PostgreSQL database. Every change now goes into 1 codebase instead of 10+, and a new client is onboarded from the admin panel instead of a new deployment.

## The problem

Each client ran its own copy of the same application, with its own database and its own deployment.

- **Slow changes:** every feature or bug fix had to be applied, tested and deployed 10+ times.
- **Many servers:** 10+ sets of servers and databases to run and maintain.
- **Slow onboarding:** a new client meant a new code copy, a new database and a new deployment.

## My role

I designed the multi-tenant architecture and led the project in a team of 2 engineers. I owned the design, the data migration plan and the go-live.

## The solution

One Rails codebase and one PostgreSQL database serve all clients. Each client is a tenant, found from the request's subdomain.

1. Each client gets its own subdomain, for example `clientname.example.com`.
2. In `ApplicationController`, a `before_action` finds the tenant by subdomain and sets a `@tenant` instance variable.
3. Every tenant-owned table has a `tenant_id` column.
4. All tenant data is loaded through the tenant's associations (for example `@tenant.leads`), so a request can only read its own client's records.
5. A new client is added from the admin panel, then the subdomain is pointed in the DNS provider and the Nginx config. No new code copy or deployment is needed.

## Data migration

I moved all client data into the single database with migration scripts, with about 2 hours of planned downtime.

1. Wrote scripts to copy each client's database into the shared database with the correct `tenant_id`.
2. Ran a full mock migration on the staging server first.
3. Checked the result with a separate verification script plus manual testing.
4. Ran the production migration at night, when traffic was lowest. Downtime was about 2 hours.

## Results

| Area | Before | After |
| --- | --- | --- |
| Codebases to change | 10+ | 1 |
| Deployments and databases | 10+ | 1 |
| Bug fixes and releases | Repeated per client | Done once for all clients |
| New client onboarding | New code copy, database and deployment | Add tenant in admin panel, then DNS and Nginx setup |

## Tech stack

Ruby on Rails, PostgreSQL, Nginx, subdomain-based tenancy, Ruby migration and verification scripts.