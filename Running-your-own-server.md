# Run your own server

With your own server, emails never leave your computer (or your network). It needs Docker, a few GB of disk for the image and the model, and about ten minutes the first time.

## With Docker (recommended)

```bash
git clone https://github.com/AnzouK/PhishLens.git
cd PhishLens
mkdir -p backend/model
huggingface-cli download AnzouKiona/phishlens-distilbert --local-dir backend/model
cd backend && docker compose up --build
```

The server is ready when the logs show `Model loaded on device=cpu`.

Then in the popup: gear icon, **Local backend (Docker)**, **Test connection**.

## Notes

- Without a Google Safe Browsing key, that check is skipped; the other threat-intelligence sources still work. Add the key in the environment as `GSB_API_KEY`.
- On another machine, use **Custom URL** with an `https://` address.
- Configuration, deployment on a server, monitoring and backups: [docs/operations.md](https://github.com/AnzouK/PhishLens/blob/main/docs/operations.md).
