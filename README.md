# Together Room Activities

Activities module for a paired Together Room app using Next.js 14, Supabase, Realtime, and Tailwind.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Set environment variables from `.env.example`.
3. Apply the Supabase migration:
   ```bash
   supabase db push
   ```
4. Import prompts:
   ```bash
   npm run seed:intimate
   ```
   To import the original deck, run the same script with that CSV path:
   ```bash
   npx tsx scripts/import-prompts.ts path/to/original_prompts.csv
   ```

## Routes

- `/activities?pairId=<uuid>`: activity room.
- `/activities/history?pairId=<uuid>`: round and category stats.

## Notes

- `get_next_prompt` is implemented as a Postgres RPC with a transaction advisory lock and immediate `prompt_history` insert.
- Intimate sessions are blocked server-side until both active pair members have enabled Intimate Mode for the requested intensity.
- Realtime subscriptions refresh active sessions, rounds, and intimate consent state.
# togetherdemo-2
