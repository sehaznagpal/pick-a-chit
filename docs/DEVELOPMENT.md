# Development

Developer notes for Pick a Chit. The product overview is in the [README](../README.md).

## Scripts

```bash
npm install
npm run dev      # http://localhost:3000
npm run lint     # typecheck
npm run build    # static output in dist/
npm run preview  # serve the build
npm run format   # Prettier
```

## Layout

| Path                   | What is in it                                                               |
| ---------------------- | --------------------------------------------------------------------------- |
| `src/App.tsx`          | State, pulling and finishing a chit, theme, developer controls              |
| `src/components/`      | The bowls, the open chit, the top bar, the calendar and the curriculum list |
| `src/data/topics.ts`   | The default topics, one per line (left out of Prettier on purpose)          |
| `src/utils/storage.ts` | Dates, streaks and `localStorage`                                           |

## Topics and data

A topic is `{ "id": "t001", "topic": "...", "unit": "Book title", "covers": "optional note" }`. To change the default set, edit `src/data/topics.ts`.

In the app, **Export** in the curriculum list downloads `{ exportedAt, topics, history }` as JSON. **Import** accepts that file, or a plain array of topics, and replaces what is stored.

Everything is kept in `localStorage` under keys that start with `pickachit_`.

## Developer mode

Add `?dev=1` to the address for two buttons: **Reset today** clears today's chits, and **+1 day** moves the app's date forward to test streaks. The date offset is stored as `pickachit_dev_offset`; delete that key to return to the real date.
