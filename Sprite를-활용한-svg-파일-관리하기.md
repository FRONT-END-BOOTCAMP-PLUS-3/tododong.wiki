## 과정

1. Figma에서 svg파일 Export
    
    ❗️ 컴포넌트 이름이 파일명과 `<symbol>`의 `id`가 됨

    ❗️ `width`, `height`를 정수로 맞추고 export 하는게 브라우저에 랜더링 했을 때 정렬이 잘 되는 느낌(경험상..)
    
<br />

2. Spritebot 다운로드
    
    여러 개의 svg 파일을 각각 `<symbol>` 요소로 변경해서 하나의 파일로 생성해주는 도구
    [spritebot](https://github.com/thomasjbradley/spritebot?tab=readme-ov-file)
    
<br />

3. `sprites.svg` 생성
    
    Spritebot에 Figma에서 다운로드 받은 svg 파일들을 업로드하고 `sprites.svg` 생성
    
    <img width="700" alt="77" src="https://github.com/user-attachments/assets/debeb673-c6eb-4abc-a225-87c276313d16" />

<br />

4. `<use>` 요소의 `href` 속성으로 원하는 svg 불러오기
    
    ```tsx
    <svg>
      <use href={`/sprites.svg#${id}`}/>
    </svg>
    
    // xlinkHref 속성으로도 불러올 수 있음 (차이점은 잘 모룸..)
    <svg>
      <use xlinkHref={`/sprites.svg#${id}`}/>
    </svg>
    ```
    

<br />

## ❗️ 유의사항

- `sprite.svg` 파일의 `fill` 속성은 경로의 색상, `stroke` 속성은 경로의 테두리 색상임
    
    `currentColor` 값을 설정하면 `color(폰트)` 색상에 따라서 색상을 변경할 수 있음

    <img width="693" alt="88" src="https://github.com/user-attachments/assets/c97d1acd-3bb9-4052-9579-c7d12e571814" />


- `<use>`의 크기를 조절하는 것이 가능한가?? (잘 모르는 내용임)
    
    **`<use>`의 `width`와 `height`는 부모 `<svg>`에 의해 제어됨**
    
    - `<svg>`의 `viewBox`와 `width`, `height`가 `<use>`에 직접 `width`, `height`를 설정하는 것보다 더 큰 영향을 준다.
    - `<use>` 내부의 요소 크기를 조정하려면 `transform="scale(x, y)"`을 사용하는 방법이 있다.
    
    → `<svg>`의 크기를 조절하면 되긴함, 근데 `<use>`에 직접 `width`, `height`로 크기를 조정한 경우도 있다고 함 …..???