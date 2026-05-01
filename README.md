# vercel-target-domain-relay

A minimal Vercel Edge HTTP relay that forwards all incoming paths to a backend
defined by the `TARGET_DOMAIN` environment variable.

## Files

```txt
.
├── api/index.js
├── package.json
├── vercel.json
└── README.md
```

## Environment Variable

Set this in Vercel:

```txt
TARGET_DOMAIN=https://your-target-domain.com
```

Do not add a trailing slash.

## Deploy

```bash
vercel --prod
```

## Behavior

Every request:

```txt
https://your-vercel-app.vercel.app/anything
```

is forwarded to:

```txt
https://your-target-domain.com/anything
```

## Notes

- This is a real relay, not a simulator.
- It forwards request bodies as streams when possible.
- It removes hop-by-hop and Vercel-specific headers.
- It returns the upstream response back to the client.
