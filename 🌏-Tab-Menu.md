🦥 HTML
---
- 여러 탭메뉴를 감싼 요소에 클래스명 `tabs`를 추가합니다.
- 메뉴를 클릭할 때 보여질 각각의 컨텐츠에는 `tab-content`라는 클래스명을 추가합니다.
- 활성화 되어있는 메뉴 및 컨텐츠에는 클래스명 `is-active`를 추가합니다.

### ✨ Basic
```html
<ul class="tabs">
  <li>Menu1</li>
  <li>Menu2</li>
  <li>Menu3</li>
</ul>

<div class="tab-content">
  Content 1
</div>
<div class="tab-content">
  Content 2
</div>
<div class="tab-content">
  Content 3
</div>
```

### ✨ Advanced
```html
<ul class="tabs">
  <li data-tab="article">Menu1</li>
  <li data-tab="article">Menu2</li>
  <li data-tab="article">Menu3</li>
</ul>
<div class="tab-content" data-tab="article">
  Content 1
</div>
<div class="tab-content" data-tab="article">
  Content 2
</div>
<div class="tab-content" data-tab="article">
  Content 3
</div>
```
- 한 페이지 내에 탭메뉴가 여러 개인 경우 `dataset`을 사용합니다.
- 두번째 탭메뉴 이후부터는 첫 메뉴 및 첫 컨텐츠에는 클래스명 `is-active`를 추가합니다.
  > 자바스크립트를 활용하여 구현하려고 했는데 아직 구현에 성공하지 못하였습니다!

❤️‍🔥 SCSS
---
```scss
$secondary-color: #5b54c6;

.tabs {
  display: flex;
  li {
    cursor: pointer;
    position: relative;
    transition: 0.25s;

    &:hover,
    &.is-active {
      color: $secondary-color;
    }
  }
}

.tab-content {
  display: none;
  &.active {
    flex-direction: column;
  }
}
```

🦄 Javascript
---
### ✨ Basic
```Javascript
const tabs = document.querySelectorAll(".tabs li");
const tabContents = document.querySelectorAll(".tab-content");

if (tabs[0]) {
  const showTabContent = event => {
    event.stopPropagation();
  const tabMenus = document.querySelectorAll(".tabs li");
  const tabContents = document.querySelectorAll(".tab-content");
    let menuIndex = [...tabs].indexOf(event.target);

    tabs.forEach(tab => {
      [...tabs].indexOf(tab) === menuIndex ? tab.classList.add("is-active") : tab.classList.remove("is-active");
    });

    tabContents.forEach(content => {
      [...tabContents].indexOf(content) === 0 && content.classList.add("is-active");
      [...tabContents].indexOf(content) === menuIndex
        ? content.classList.add("is-active")
        : content.classList.remove("is-active");
    });
  };

  tabs.forEach(tab => {
    [...tabs][0].classList.add("is-active");
    [...tabContents][0].classList.add("is-active");
    tab.addEventListener("click", showTabContent);
  });
}
```
### ✨ Advanced
```Javascript
const tabs = document.querySelectorAll(".tabs li");
const tabContents = document.querySelectorAll(".tab-content");

if (tabs[0]) {
  const showTabContent = event => {
    event.stopPropagation();
    const tabName = event.target.dataset.tab;
    const tabs = document.querySelectorAll(`[data-tab='${tabName}']`);
    const tabContents = document.querySelectorAll(`.tab-content[data-tab='${tabName}']`);
    let menuIndex = [...tabs].indexOf(event.target);

    tabs.forEach(tab => {
      [...tabs].indexOf(tab) === menuIndex ? tab.classList.add("is-active") : tab.classList.remove("is-active");
    });

    tabContents.forEach(content => {
      [...tabContents].indexOf(content) === 0 && content.classList.add("is-active");
      [...tabContents].indexOf(content) === menuIndex
        ? content.classList.add("is-active")
        : content.classList.remove("is-active");
    });
  };

  tabs.forEach(tab => {
    [...tabs][0].classList.add("is-active");
    [...tabContents][0].classList.add("is-active");
    tab.addEventListener("click", showTabContent);
  });
}
```
- `event.target`을 활용하여 클릭한 메뉴의 `dataset`을 파악하고, 동일한 `dataset`을 가지고 있는 컨텐츠에 클래스명 `is-active`를 추가하여 활성화 합니다.