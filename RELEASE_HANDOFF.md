# PangPangPang Frontend Release Handoff

The app is already released, so frontend changes may be deployed later than
backend changes. Treat backend compatibility as the source of truth.

## Before Requesting Play Store Deployment

1. Confirm the backend compatibility release is already deployed.
2. Confirm the released app still works against the backend defaults.
3. Test this frontend build against the same backend.
4. Ask the backend owner before switching to any new safe endpoint.

## Backend Compatibility Assumptions

The current released app keeps using:

- `GET /api/users/me`
- `GET /api/search/query`

The next app may move to safer endpoints only after the backend release exists:

- `GET /api/users/me-safe`
- `GET /api/search/query-safe`

Do not assume `ENABLE_STRICT_RAG=true` in production. The backend default should
remain `ENABLE_STRICT_RAG=false` until the app has been tested against empty
dictionary/evidence cases.

## Local Test Checklist

- Login: Kakao login in production mode, dev login only with
  `--dart-define=ALLOW_DEV_LOGIN=true`.
- Splash: app should enter login/home even if notification initialization is
  slow.
- Home: user profile and risk data render.
- Diagnosis: image upload and result screen render.
- Dictionary: API failure does not show fake data as if it were real.
- Fortune: API failure shows a retry message instead of a fake result.
- My Page: diagnosis list/detail/delete work.
- Game: score submit and ranking work.

## Build Flag Guidance

Production-like build:

```powershell
puro flutter build apk --dart-define=PRODUCTION=true
```

Local dev-login build:

```powershell
puro flutter run -d chrome --dart-define=ALLOW_DEV_LOGIN=true
```

Do not submit a Play Store build with `ALLOW_DEV_LOGIN=true`.

Before the backend disables `/auth/dev-login`, confirm the currently released
Play Store app was built with `PRODUCTION=true`. If not, release a fixed app
first or coordinate a temporary backend compatibility flag.
