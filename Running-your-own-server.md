# Run your own server

With your own server, emails never leave your computer (or your network), except the link addresses sent to the threat-intelligence lists. It needs Docker, a few GB of disk for the image and the model, and about ten minutes the first time.

## With Docker (recommended)

```bash
git clone https://github.com/AnzouK/PhishLens.git
cd PhishLens
mkdir -p backend/model
huggingface-cli download AnzouKiona/phishlens-distilbert --local-dir backend/model
cd backend && docker compose up --build
```

The server is ready when the logs show `Text model loaded from ...`. Check it with `curl http://127.0.0.1:8000/health`: it shows the version and the text model in use.

Then in the popup: gear icon, **Local backend (Docker)**, **Test connection**. The browser asks once for permission to reach `127.0.0.1` and `localhost` (when you choose the option or press **Test connection**). Accept it; the permission covers those addresses only.

## Notes

- **The text model:** a self-hosted server uses the public English model (`AnzouKiona/phishlens-distilbert`). It flags far more legitimate mail than the multilingual model of PhishLens Cloud, which is private because part of its training mail is. The settings warn about it.
- **Google Safe Browsing:** without a key, that check is skipped; PhishTank, URLhaus and Spamhaus still work. Add `GSB_API_KEY` to the `environment` section of `backend/docker-compose.yml`.
- **On another machine:** use **Custom URL** with an `https://` address. The browser asks for permission to reach that host alone when you save the address or press **Test connection**. With `http://` to a server outside your network, the settings ask you to confirm.
- **Another text model:** download it into `backend/model/<owner>--<name>`, then start with `HF_MODEL_REPO=<owner>/<name> docker compose up` (the local image works offline). Each model is kept in its own folder, so you can switch back. Details in [docs/operations.md](https://github.com/AnzouK/PhishLens/blob/main/docs/operations.md#switch-the-text-model).
- **OCR languages:** the Docker image reads text in images in many languages; `OCR_LANG=eng` forces English only.
- **A server shared by several people:** limits are counted per IP address. `RATE_LIMIT_DEFAULT` (60 per minute when unset) applies to every route without a limit of its own, and `RATE_LIMIT_ANALYSE` is 30 per minute, so a shared server may need higher values. See the [configuration table](https://github.com/AnzouK/PhishLens/blob/main/docs/operations.md#configuration).
- Deployment on a server, monitoring and backups: [docs/operations.md](https://github.com/AnzouK/PhishLens/blob/main/docs/operations.md).
