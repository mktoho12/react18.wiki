React18 + TypeScriptでこんなコンポーネントを作ったのですが、、、

```tsx
import { FC } from "react"

type Props = {
  border?: boolean
}

const SuperCoolComponent: FC<Props> = ({ border, children }) => (
  <section>
    <h1>すごくかっこいいコンポゥネント</h1>
    {border ?
      <div className="border-solid">{children}</div> :
      <>{children}</>
    }
  </section>
)

export default SuperCoolComponent
```

「childrenプロパティはないよ！」って言われてエラーになる。

```
./components/SuperCoolComponent.tsx:7:50
Type error: Property 'children' does not exist on type 'Props'.

   5 | }
   6 |
>  7 | const SuperCoolComponent: FC<Props> = ({ border, children }) => (
     |                                                  ^
   8 |   <section>
   9 |     <h1>すごくかっこいいコンポゥネント</h1>
  10 |     {border ?
info  - Checking validity of types . ELIFECYCLE  Command failed with exit code 1.
```

PropsWithChildrenという型を使うとchildrenが追加されるので、これを使うとよい。

```tsx
type Props = PropsWithChildren<{
  border?: boolean
}>
```

Propsに直接追加してもよい。必ずchildrenが必要なコンポーネントならこっちの方がよいかも。
コンポーネントを使うときに子要素がないとエラーになって、型チェックがより厳密になる。

```tsx
type Props = {
  border?: boolean
  children: ReactNode
}
```