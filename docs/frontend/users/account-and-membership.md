# Account And Membership

## Identity Model

Each user has a stable UUID stored in WordPress and used by the backend as the primary identity.

The backend does not use integer WordPress user IDs as its main identity key.

## Membership Model

The live product model is binary:

- free
- paid

Each user has their own encrypted database on the backend. The plan is stored in that database, in the `membership` field of `user_meta`.

## Free Users

Free users can view and download their data and cancel a run that is still going. They cannot change anything or start runs.

The backend enforces this on every request. A customer whose paid plan ends is treated the same way: read-only, never locked out.

Credit only pays for runs, so it can be bought only with a paid plan.

## Paid Users

Paid users can create and update presets, content, runs, and related user data.

Paid status is also what unlocks normal write flows from the frontend.

## Provisioning

On signup, the WordPress plugin creates the user's UUID and calls `POST /api/users`.

The backend locks the user's data key with their password and with a recovery code, creates their encrypted database, adds the starter preset and its content, and holds the data key in RAM.

The recovery code is shown until the user confirms they have saved it, for up to an hour. If set-up is cut short, signing in again finishes it and gives a new code.

## Membership Changes

WordPress calls the backend membership endpoints through the plugin:

- `POST /api/users/{uuid}/activate`
- `POST /api/users/{uuid}/deactivate`

The backend updates the plan in the user's database. If it cannot be reached, the website tries again every five minutes.

A 24-hour trial returns to Free within about five minutes of ending.

