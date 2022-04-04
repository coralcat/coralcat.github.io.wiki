🦥 HTML
---
- ~~스크롤이 행해지는 요소의 최하단에 `<div class="scroll-to-top"></div>` 추가합니다.~~
  > 모든 페이지에 적용하므로 스크립트로 해당 요소를 생성하도록 변경하였습니다.
- 스크롤을 올리면 클래스명 `is-active`를 추가합니다.
- 스크롤을 내리거나 스크롤이 최상위 혹은 최상위에서 떨어진 값이 50 이하일 경우, 클래스명 `is-active`를 삭제합니다.

```html
<div class="scroll-to-top"></div>
```
- 해당 소스코드를 페이지에 직접 넣지 않고, 스크립트로 생성합니다.

❤️‍🔥 SCSS
---
```scss
$primary-color: #7682f8;
$secondary-color: #5b54c6;

.scroll-to-top {
  position: fixed;
  bottom: -4rem;
  right: 2rem;
  transition: bottom 0.25s;
  width: 3rem;
  height: 3rem;
  border-radius: 50%;
  background: $secondary-color
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' height='24' viewBox='0 0 24 24' width='24'%3E%3Cpath d='M0 0h24v24H0V0z' fill='none'/%3E%3Cpath fill='white' d='M4 12l1.41 1.41L11 7.83V20h2V7.83l5.58 5.59L20 12l-8-8-8 8z'/%3E%3C/svg%3E")
    no-repeat center;
  box-shadow: 0 3px 9px -4px $primary-color;
  cursor: pointer;
  z-index: 50;

  &.is-active {
    bottom: 2rem;
  }
}
```

🦄 Javascript
---
### ✨ Basic
```Javascript
const content = document.querySelector(".content");
const wrapper = document.querySelector(".content > .wrapper");
const scrollToTop = document.createElement("div");
scrollToTop.classList.add("scroll-to-top");
wrapper.appendChild(scrollToTop);

let lastScrollTop = 0;

wrapper.addEventListener("scroll", () => {
  let currentScrollTop = wrapper.scrollTop;

  if (currentScrollTop > 50) {
    if (currentScrollTop > lastScrollTop) {
      //Scroll down
      scrollToTop.classList.remove("is-active");
    } else {
      //Scroll up
      scrollToTop.classList.add("is-active");
    }

    lastScrollTop = currentScrollTop;
  } else {
    scrollToTop.classList.remove("is-active");
  }
});

scrollToTop.addEventListener("click", () => {
  wrapper.scrollTo({top: 0, behavior: "smooth"});
  content.scrollTo({top: 0, behavior: "smooth"});
});
```