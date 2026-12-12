This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Docker

Build and run the production image:

```bash
docker build -t portfolio .
docker run --rm -p 3000:3000 portfolio
```

Open [http://localhost:3000](http://localhost:3000).

## VPS Deployment

The Compose stack runs the Next.js app behind Caddy. Caddy obtains and renews HTTPS certificates automatically.

1. Point the domain and `www` DNS records to the VPS IPv4 address. Allow inbound TCP ports 80 and 443, and UDP port 443 if you want HTTP/3.
2. Install Docker Engine with the Compose plugin on the VPS and clone this repository.
3. Create the production environment file and set the domain:

	```bash
	cp .env.example .env
	```

4. Build and start the services:

	```bash
	docker compose up -d --build
	```

5. Check service status and logs:

	```bash
	docker compose ps
	docker compose logs -f
	```

To deploy updates after pulling the latest code, run `docker compose up -d --build`. Caddy's certificate data is stored in named Docker volumes and survives container recreation. Keep `.env` private and do not commit it.

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
