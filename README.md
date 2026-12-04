# Pick a Chit

A daily learning ritual: pull a paper chit from a bowl, speak about the topic for one minute, mark it done.

**Live:** https://pick-a-chit.vercel.app · **Built by:** [Sehaz Nagpal](https://sehaznagpal.vercel.app)

![A chit pulled from the bowl, with a one minute timer and a Mark as done button](docs/screenshot.png)

## Why I built it

I wanted a small daily way to remember what I read in design books, by saying it out loud.

## What it does

- Pull a random chit from the bowl. Each one is a topic with a short note on what it covers.
- Start a one minute timer, talk, and mark the chit done. It drops into the done bowl.
- Keep a streak, and look back on a calendar of the days you did.
- Browse all 188 topics, grouped by the book they come from.
- Switch between light and dark, and export or import your data.

![The curriculum list: topics grouped by book, with export and import](docs/curriculum.png)

## Design decisions

- **One open chit at a time:** an unfinished chit carries over, so you cannot reroll for an easier topic.
- **A random pull:** it removes the question of what to study next, at the cost of control over the order.
- **One minute to speak:** short enough to do every day, too short to go deep.
- **Everything stays in your browser:** no account and no server. The trade-off is that moving to another device means exporting and importing, not syncing.

## What I'd measure

How many days a week at least one chit gets marked done. The app has no analytics yet.

## What I'd do differently

Make adding your own topics easy inside the app, not only by importing a file.

## Built with

React, TypeScript, Vite and Tailwind CSS, deployed on Vercel. First built in Google AI Studio.

## Run it locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Developer notes are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## License

The code is [MIT licensed](LICENSE). The books named in the topic list belong to their authors and publishers.
