# Angular Posts

A small Angular 14 learning project that lists posts and their comments from [JSONPlaceholder](https://jsonplaceholder.typicode.com/), with forms for adding both.

## Implementation highlights

- Routing with a redirect, a parameterised `comments/post/:postId` route and a wildcard not-found page ([routes](src/app/app-routing.module.ts))
- A shared [service](src/app/posts.service.ts) that fetches data with `HttpClient` and passes new entries between components through RxJS `Subject`s
- Template-driven forms with required, minimum-length and email-pattern validation ([comment form](src/app/comment-post/comment-post.component.html))
- Typed [post and comment models](src/app/posts.ts)

| Route | View |
| --- | --- |
| `/posts` | Post list and add-post form |
| `/comments` | Posts with a button to open each one's comments |
| `/comments/post/:postId` | One post's comments and add-comment form |

## Run locally

Requires a Node.js version supported by Angular 14 (for example Node 16) and npm.

```sh
npm ci
npm start
```

Open `http://localhost:4200`. `npm run build` writes to `dist/jjproject`.

## Limitations

- New posts and comments exist only in memory; nothing is sent to the API, and a reload discards them.
- Comments are filtered in the browser after downloading the whole collection.
- There are no navigation links between the two sections and no loading or error states.
- Subscriptions to the new-entry streams are never released, so revisiting a view can add an entry more than once.
- The only [spec](src/app/posts.service.spec.ts) does not provide `HttpClient`, so it is expected to fail as written.

## Author

Jovan Jovanovic, per the Git history.
