# Patterns & Conventions

## API Routes

All API routes follow this shape:

```ts
// Success
return Response.json({ data: result });

// Error
return Response.json({ error: "Description" }, { status: 400 });
```

Validation with zod at the top of every route:
```ts
const schema = z.object({ email: z.string().email(), name: z.string().min(1) });
const body = schema.safeParse(await req.json());
if (!body.success) {
  return Response.json({ error: body.error.flatten() }, { status: 400 });
}
```

Auth check: always first, return 401 early:
```ts
const session = await auth();
if (!session?.user) {
  return Response.json({ error: "Unauthorized" }, { status: 401 });
}
```

## Components

- **Named exports**: `export function Button()` not `export default`
- **Props interface**: defined above the component, named `{Component}Props`
- **No barrel exports**: import from the component file directly, not from `index.ts`
- **shadcn/ui components**: in `src/components/ui/` — don't modify, extend by wrapping

## Services

All business logic lives in `src/lib/services/`. Each service is a plain object with async methods:

```ts
// src/lib/services/user.ts
export const UserService = {
  async getByEmail(email: string) { ... },
  async create(data: CreateUserInput) { ... },
  async updateSubscription(userId: string, plan: Plan) { ... },
};
```

Routes call services, services call Prisma. Never import `prisma` directly in a route file.

## Testing

- Framework: Vitest + @testing-library/react
- Run: `bun test` (all) or `bun test src/lib/services` (specific)
- Write tests for: new features, bug fixes (regression test the fix)
- Skip tests for: refactors, style changes, dependency updates
- Mock Prisma with `vitest.mock()` in service tests
