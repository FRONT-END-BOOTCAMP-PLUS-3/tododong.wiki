## 문제

MacOS + 크롬으로 아래 페이지를 방문했을 때 채팅(`textarea`) 작성 후 `Enter` 키 입력 시 이벤트가 두 번 발생하는 현상

![66](https://github.com/user-attachments/assets/1b4d445a-40ad-46d7-b0e1-f2334d6ee8c1)

<br />

## 원인

<ul>
<li>
<p><code>IME (Input Method Editor)</code> 처리 방식 차이</p>
<blockquote>
<p><strong>IME 란?</strong></p>
<p>조합형 문자를 입력할 수 있도록 도와주는 소프트웨어</p>
<p>알파벳 언어는 키보드의 키 하나가 곧바로 문자 하나로 입력된다. <code>a</code> → <code>a</code></p>
<p>한글 같은 조합형 문자는 하나의 글자가 여러 개의 키 입력을 조합하여 완성됨. <code>ㅎ</code> + <code>ㅏ</code> + <code>ㄴ</code> = <code>한</code></p>
</blockquote>
<p>한글 입력 과정에서 조합을 확정하고 <code>Enter</code>를 누르면 브라우저에 입력 완료 신호를 보냄</p>
<p>이 과정에서 <code>compositionstart</code>, <code>compositionupdate</code>, <code>compositionend</code> 같은 이벤트가 발생하는데 운영체제, 브라우저마다 처리 방식이 상이하다.</p>
<ul>
<li>
<p>운영체제</p>

OS | Enter 입력 흐름 (한글 입력 시)
-- | --
Windows | 한글 입력 → compositionend → keydown(Enter)
MacOS | 한글 입력 → keydown(Enter) → compositionend → keydown(Enter)


<p><strong>Mac</strong>에서는 한글 입력 후 <code>Enter</code> 키를 입력하면 <code>compositionend</code> 상태로 변환 되기 전 입력을 받고, 한 번 더 <code>keydown(Enter)</code>가 트리거 됨</p>
<p><strong>Windows</strong>는 한글 입력 중일 때 <code>e.key</code> 가 Process를 반환하고 <code>Enter</code> 키를 입력하면 <code>compositionend</code> 로 상태 변환 및 <code>keydown</code> 이벤트를 발생시킨다.</p>
</li>
<li>
<p>브라우저</p>
<p>Chrome (특히 MacOS)에서는 IME 조합 후 <code>compositionend</code> 이벤트를 발생시키면서, <code>Enter</code>를 다시 감지하는 경우가 있음</p>
<p>Firefox는 정상적으로 동작</p>
</li>
</ul>
</li>
</ul>

<br />

## 개선

`compositionend`가 발생하기 전까지는 `Enter` 이벤트를 발생 방지

- `isComposing` 상태 관리
    
    ```jsx
    const [isComposing, setIsComposing] = useState(false);
    
    const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
      if (e.key === "Enter" && !isComposing) {
        e.preventDefault();
        console.log("입력 완료");
      }
    };
    
    return (
      <textarea
        onCompositionStart={() => setIsComposing(true)}
        onCompositionEnd={() => setIsComposing(false)}
        onKeyDown={handleKeyDown}
      />
    );
    ```
    
- `e.nativeEvent.isComposing` 속성 확인
    
    ```jsx
    const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
      if (e.key === "Enter" && !e.nativeEvent.isComposing) {
        e.preventDefault();
        console.log("입력 완료");
      }
    };
    
    return (
      <textarea
        onCompositionStart={() => setIsComposing(true)}
        onCompositionEnd={() => setIsComposing(false)}
        onKeyDown={handleKeyDown}
      />
    );
    ```
    

또 다른 방법은 `onKeyUp` 이벤트를 사용하는 것. `onKeyUp` 이벤트는 `isComposing` 속성이 `false`로 계산되기 때문에 조합이 완료된 것으로 간주.

아래 참조한 블로그에 상세히 잘 설명되어 있습니다. 😁 

[https://velog.io/@darr/React-onKeyDown-한글-입력-시-두번-실행되는-문제](https://velog.io/@darr/React-onKeyDown-%ED%95%9C%EA%B8%80-%EC%9E%85%EB%A0%A5-%EC%8B%9C-%EB%91%90%EB%B2%88-%EC%8B%A4%ED%96%89%EB%90%98%EB%8A%94-%EB%AC%B8%EC%A0%9C)