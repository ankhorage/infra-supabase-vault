# Public API

## createInfraAdapter

Kind: `function`
Module: `src/features/secret-store-infrastructure/composition/createInfraAdapter.ts`
Source: `src/features/secret-store-infrastructure/composition/createInfraAdapter.ts:19:1`

Create the canonical Supabase Vault Infra service adapter.

The selected Supabase database lifecycle owns schema bootstrap from the public Vault migration.
Infra discovery, planning and `up` therefore require no host PostgreSQL connection. A trusted SQL
client remains necessary only for explicitly confirmed destructive namespace deletion.

### Signatures

- `(options?: { readonly client?: SupabaseVaultSqlClient; }) => InfraServiceAdapter`
  - options: `{ readonly client?: SupabaseVaultSqlClient; }` (optional)
  - returns: `InfraServiceAdapter`

## infraAdapterDescriptor

Kind: `value`
Module: `src/constants/infra.ts`
Source: `src/constants/infra.ts:5:14`
