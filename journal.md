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
Converting the typescript template that I created at day one to normal JavaScript. The reason for this is that I would get a better understanding of React in a normal environment so I can possibly help others.

At first I thought it could be easily done by just initializing the directory `client` as a next.js application but that didn't work out... I assume it had to do with the modules conflicting with the dependencies from othere directories. What worked for me was deleting the repository and cloning it.
```BASH
    j front # ZSH plugin to navigate to a dir with name that is similar to keyword.
    rm -rf client
    yarn create next-app client
    cd ../../ && rm -rf frontend-applications
    gh repo clone bommezijn/frontend-applications
```
Besides the transition to JavaScript, I also listened to the talk thatt Angelo gave us, it was about styling and some hooks.

**styling**

About styling there was the information about preprocessors and what not, One of the more popular options that we've been talking about is; [Sass](https://sass-lang.com/), and [styled-components](https://styled-components.com).

For me personally, I am using [CSS-Modules](https://github.com/css-modules/css-modules). The reason for this is so I can continue writing css in a regular way but also have it on component level. Besides that, it is buil-in next.js, requiring zero configuration.

```JSX
import styles from './Component/Example/Example.module.css'
const ExampleComponent = () => {
  return (
    <>
      <h1 className={styles.title}> hi </h1>
    </>
  )
}
```
```CSS
/* Example.module.css */
  .title {
    font-family: helvetia;
    color: #FFCC00;
  }
```
**Hooks**  
We also talked about the hook `useContext`, `createContext`, and `useEffect`. What it is and how we can use Context to create a wrapper element that provides its children with specific data.

**Key elements**
* `useEffect`: React hook that runs after (re-)rendering of a component, but only if any of the dependencies changed. Not before but after the component is rendered. It is commonly used when you would need to run some side effects such as HTTP requests.
  * ```JSX
    useEffect(() => {
        //Side effect that activates after render.
    }, [dependencyList]) //Can also be empty, will only activate once at the first time.```
* `createContext` && `useContext`: The hook way to pass data through multiple components. Kind of like a 'global' variable that is accessible by all within a scope. But it should be used sparingly, as it makes component reuse difficult.
  * ```JSX
    const Context = createContext('Default Value')
    //some file
    const xyz = useContext('dark theme')
    <Context.Provider value={xyz}>
    {...Components}
    </Context.Provider>
    ```
* `useState`: Lets you add state to components. It requires some syntax that might be weird for people just getting into the framework.
  * ```JSX
    import { useState } from 'react'
    const Component = () => {
      const [data, setData] = useState('Default Value')
      /* To change the value of data, you use the setData function. */
      setData('not so default anymore')
      console.log(data) //returns 'not so default anymore'
      //....
    }
    ```
## Day 3
> Providing data context to the user with `useContext`

The day started with a talk about combining 3D.js with React. Angelo explained how d3.js and react in a sense is similar to water and oil, in the first instance they aren't compatible but with some configuration it can mix well.

[codesandbox about connecting d3.js and react](https://codesandbox.io/s/hva-demo-dag3-tnn6g)

**Key elements**
* `useRef`: React hook to directly access DOM nodes, but also persist a mutable value across rerenders.

## Day 4
`useMemo()` vs `useEffect()`

Since frontend-data it's been bugging me that my API-key was accessible for everyone that knows how to use the dev-tools. For that I've been researching how to hide the keys. The prime reason for the key being accessible by the client is because I've been fetching data from the client-side. So the solution to this would be to render it server-side.

First idea was to create my own API that calls the API and returns data.
```JS
app.get('/api/popularListing', async (req, res) => {
  const pageNumber = parseInt(req.query.page)

  if (!pageNumber) {
    return res.json({"error":"invalid query"})
  } else {
    try {
      const response = await fetch(`https://api.themoviedb.org/3/person/popular?api_key=${process.env.API_KEY}&page=${req.query.page}`)
      const data = await response.json()
      return res.json(await data)
    } catch (error) {
      console.error(`/api/populrListing:`,error)
    }
  }
})
```

This works but wasn't elegant. I would need to host this application somewhere and use that hosting as URL. The limit to this would be dependent on the host. **But there is a solution.**

Next.js has their own solution to it, API routes. Within the pages directory there is a directory called API. Each file in it is a separate route, e.g. `URL/api/popular`.

Here I fetched the information I desired and made a similar function;
```JS
export default async function handler(req, res) {
  if (!parseInt(req.query.page)) {
    res.status(200).json({
       message: 'Invalid page number',
       success: false
      })
  } else {
    try {
      const response = await fetch(`https://api.themoviedb.org/3/person/popular?api_key=${process.env.NEXT_PUBLIC_API_KEY}&page=${req.query.page}`)
      const data = await response.json()
      return res.status(200).json(await data)
    } catch (error) {
      res.status(200).json({ error: 'error'})
    }
  }
}
```
:tada: my API_KEY is finally secure and not shared.
## Day 5
Something about architecture of a proper react application.
[Article about react architectures and directories](https://itnext.io/react-project-architecture-641da390ebe7)

I've added a start of the bar chart in the application with the Context Provider. In my opinion it might've not been the best combination, because of the change in the data and in retrospect of modularity. For that I've put it on the side and continued in another way.
# Week 2
## Day 6
Week 2, I haven't done too much today as I was mostly busy with helping others and continued playing around with build tools and all that. For example with linting before committing, this way my repository only contains clean code.

This didn't really work out, I assume it is because the way I've setup this workspace. My attempt for this was to initialize the workspace with husky and lint-staged. But it wasn't working the way I would've liked.

Besides this I've been updating the structure of the application for reusability.

## Day 7
Continued what I did in day 6.


## Day 8
Today I refactored the component BarChart for it to be more modular, right now you can give it a dataset, sizing, and the x and y scale keys.

In theory the BarChart can be reused for every dataset that receives objects with numerical and textual values.
## Day 9
Writing documentation for D-day.
## D-Day
Presentation day :tada:
