`next.config.ts`

```jsx
const nextConfig = {
    images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'upload.wikimedia.org',
        port: '',
        pathname: '/**',
      },
    ],
  },
};
```

<br />

## **외부 이미지 허용이 필요한 이유**

- Next.js의 `<Image />` 컴포넌트는 이미지 최적화(`lazy loading`, `자동 크기 조정`, `웹포맷 변환`) 기능을 제공합니다.
- 보안상 **허용된 도메인의 이미지만 로드 가능**하도록 제한되어 있습니다.