My journey through the process of integrating a data visualisation in reactjs, specifically next.js.

- [Week 1](#week-1)
  - [Day 1](#day-1)
    - [Day 0](#day-0)
    - [Day 1](#day-1-1)
  - [Day 2](#day-2)
  - [Day 3](#day-3)
  - [Day 4](#day-4)
  - [Day 5](#day-5)
- [Week 2](#week-2)
  - [Day 6](#day-6)
  - [Day 7](#day-7)
  - [Day 8](#day-8)
  - [Day 9](#day-9)
  - [D-Day](#d-day)

# Week 1

## Day 1
### Day 0
Setting up the application with a backend API, Nextjs TS and a workspace element from Yarn. Read more about it at [project-setup](./project-setup.md)
### Day 1
```bash
cd frontend-applications && rm -rf *
yarn create next-app client && mkdir backend
yarn init && yarn add npm-run-all
```
With some extra work for setting up the [package.json scripts](https://github.com/bommezijn/frontend-applications/blob/f2a7d051bb6536aff1981ec253811f69399cc372/package.json#L13-L20) for concurrent run-times.

```json
...
"scripts": {
    "dev:backend": "cd backend && nodemon index.js",
    "dev:client": "cd client && yarn run dev",
    "dev": "run-p dev:*",
    "lint:backend": "cd backend && yarn run lint",
    "lint:client": "cd client && next lint",
    "lint": "run-s lint:*"
  },
...
```

## Day 2

## Day 3
Providing data context to the user with `useContext`
## Day 4
`useMemo()` vs `useEffect()`
## Day 5
Something about architecture of a proper react application.
[Article about react architectures and directories](https://itnext.io/react-project-architecture-641da390ebe7)
# Week 2

## Day 6

## Day 7

## Day 8

## Day 9

## D-Day
Presentation day :tada: