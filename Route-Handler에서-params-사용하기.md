## Intro

Next.js 15 버전이 되면서 몇가지 변동 사항이 있는데, 그 중 `page`와 `route`의 `params`에 대한 변화가 포함되어 있다.

![99](https://github.com/user-attachments/assets/d30481f3-4c75-4518-bc1a-d76da42dd305)


[Next.js 공식 문서](https://nextjs.org/docs/app/building-your-application/upgrading/version-15#route-handlers)


<br />

## 내용

Dynamic Route(동적 라우트)의 Route Handlers(`route.ts`)에서 `params`가 `Promise` 객체로 변경되어 `await`를 붙여주어야 한다. 

```
Error: Route "/api/game/[game-id]/videos" used params["game-id"]. 
params should be awaited before using its properties. 
Learn more: https://nextjs.org/docs/messages/sync-dynamic-apis
at GET (app/api/game/[game-id]/videos/route.ts:8:22)
```

```tsx
// Before
type Params = { slug: string }
 
export async function GET(request: Request, segmentData: { params: Params }) {
  const params = segmentData.params
  const slug = params.slug
}
 
// After
type Params = Promise<{ slug: string }>
 
export async function GET(request: Request, segmentData: { params: Params }) {
  const params = await segmentData.params
  const slug = params.slug
}
```

`page.tsx`에서도 동일하게 `params`나 `searchParams`를 파라미터에서 받아오려면 `await`를 붙여주어야 한다. 

```tsx
import { use } from 'react'
 
type Params = Promise<{ slug: string }>
type SearchParams = Promise<{ [key: string]: string | string[] | undefined }>
 
export default function Page(props: {
  params: Params
  searchParams: SearchParams
}) {
  const params = use(props.params)
  const searchParams = use(props.searchParams)
  const slug = params.slug
  const query = searchParams.query
}
```