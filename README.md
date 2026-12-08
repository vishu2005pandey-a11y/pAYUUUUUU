# PayU Checker API

FastAPI PayU checker API ready for Vercel or local deployment.

## Endpoints

- `GET /` — health check
- `GET /payu?amount=1&cc=NUM|MM|YY|CVV&proxy=user:pass@host:port&key=ladle`

## Environment Variables (optional)

- `PAYU_API_KEY` (default: `ladle`)
- `PAYU_CHECKOUT_DELAY` (default: `3`)

## Local Run

```bash
pip install -r requirements.txt
python main.py --port 9200
```
