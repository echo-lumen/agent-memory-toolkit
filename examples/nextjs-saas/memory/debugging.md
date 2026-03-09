# Debugging Notes

## Prisma Connection Pool Exhaustion (Vercel)
**Problem**: Random `PrismaClientKnownRequestError: Can't reach database server` errors on Vercel after ~50 requests.
**Root cause**: Vercel serverless functions each create a Prisma client. Default pool size (num_cpus * 2 + 1) is too high when many functions run concurrently.
**Fix**: Add `?connection_limit=5` to `DATABASE_URL` in Vercel env vars. Also use singleton pattern in `src/lib/db.ts`:
```ts
const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };
export const prisma = globalForPrisma.prisma || new PrismaClient();
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

## Stripe Webhook Signature Verification
**Problem**: `stripe.webhooks.constructEvent()` throws `Webhook signature verification failed` when testing locally with curl.
**Fix**: Don't manually POST to the webhook endpoint. Use `stripe listen --forward-to localhost:3000/api/webhooks/stripe` which handles signing correctly. The raw request body must not be parsed — use `export const config = { api: { bodyParser: false } }` in the route.

## Next.js revalidatePath Inside try/catch
**Problem**: `revalidatePath('/dashboard')` silently fails when called inside a try/catch block in a Server Action.
**Root cause**: `revalidatePath` throws internally (Next.js redirect mechanism). Catching it swallows the revalidation.
**Fix**: Call `revalidatePath` after the try/catch, not inside it. Or re-throw if the error is a Next.js internal error.

## shadcn/ui Dialog Not Closing
**Problem**: Dialog stays open after form submission inside it.
**Fix**: Use controlled mode with `open` and `onOpenChange` props. Set `open=false` after successful submission. The `DialogClose` component doesn't work with async form handlers.
