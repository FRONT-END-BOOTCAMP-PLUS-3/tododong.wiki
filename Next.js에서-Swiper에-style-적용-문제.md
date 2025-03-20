## 문제

경기 상세 페이지에서 스케줄 페이지로 이동하면 날짜 선택 Swiper의 간격이 달라짐

<img width="1440" alt="44" src="https://github.com/user-attachments/assets/4033d26d-94d0-4a59-a767-c0900172ea1f" /> <br />

"아래 스크린샷처럼 Swiper의 간격이 달라지는 문제"
<img width="1440" alt="55" src="https://github.com/user-attachments/assets/cb0971b0-7cb6-497b-aae4-be2345564e87" /> <br />

<br />

## 원인

- `swiper.scss`를 사용하면 Swiper 기본 스타일이 전역 CSS로 적용, 다른 컴포넌트나 페이지에도 Swiper의 스타일이 영향을 미침
- 경기 상세 페이지를 요청할 때, Swiper의 스타일 적용에 필요한 `swiper.scss`가 함께 응답되는데, 스케줄 페이지에 있는 Swiper에 영항

<br />

## 개선

- Swiper 스타일을 전역이 아닌 SCSS 모듈로 적용
    
    ```tsx
    import { Swiper, SwiperSlide } from "swiper/react";
    import styles from "./Example.module.scss";
    
    export default function Example() {
      return (
        <div className={styles.container}>
          <Swiper>
            <SwiperSlide className={styles.swiperSlide} >Slide 1</SwiperSlide>
            <SwiperSlide className={styles.swiperSlide} >Slide 2</SwiperSlide>
          </Swiper>
        </div>
      );
    }
    ```

- 기존 스타일 코드 수정
    
    `Example.module.scss`

    `!important` 제거
    ``` scss
    .swiperSlide {
       // width: 182px !important;
       width: 182px;
       flex-shrink: 0;
    }
    ```