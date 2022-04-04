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
const modals = document.querySelectorAll(".modal");

if (modals[0]) {
  const openModal = event => {
    event.preventDefault();
    const modalData = event.target.dataset.modal;
    const targetModal = document.getElementById(modalData);
    if (targetModal) {
      targetModal.classList.add("is-active");
    }
  };

  const modalButtons = document.querySelectorAll("[data-modal]");
  modalButtons.forEach(button => {
    button.addEventListener("click", openModal);
  });

  const closeModal = event => {
    const modal = event.target.closest(".modal");
    modal.classList.remove("is-active");
  };

  const closeButtons = document.querySelectorAll(".close");
  if (closeButtons) {
    closeButtons.forEach(close => {
      close.addEventListener("click", closeModal);
    });
  }
}
```

중첩모달의 경우
```Javascript
const modals = document.querySelectorAll(".modal");
const alertModal = document.querySelector(".modal-alert");
const confirmModal = document.querySelector(".modal-confirm");

if (modals[0]) {
  const alertModalContent = alertModal.querySelector(".modal-content");
  const confirmModalContent = confirmModal.querySelector(".modal-content");

  // Modal Messages
  const modalMessage = {
    advancedSearch: "검색할 조건이 없습니다.",
    apply: "적용이 완료되었습니다.",
    ...
  };

  const initialize = () => {
    modals.forEach(modal => {
      modal.classList.remove("is-active");
      modal.removeAttribute("onclick");
    });

    alertModal.classList.remove("modal-apply");
  };

  const openModal = event => {
    event.preventDefault();
    const modalData = event.target.dataset.modal;
    const targetModal = document.getElementById(modalData);
    if (targetModal) {
      targetModal.classList.add("is-active");

      const inputs = targetModal.querySelectorAll("input");
      if (inputs[0]) {
        targetModal.querySelector("[data-modal]").addEventListener("click", () => {
          inputs.forEach(input => {
            setTimeout(() => {
              input.value = "";
            }, 500);
          });
        });
      }
    }

    const openConfirmModal = () => {
      confirmModal.classList.add("is-active");
      const submit = confirmModal.querySelector(".btn-submit");
      for (const property in modalMessage) {
        modalData === `${property}` && (confirmModalContent.innerHTML = `${modalMessage[property]}`);
      }

      const openAlertModal = event => {
        const modalData = event.target.dataset.modal;
        alertModal.classList.add("is-active");
        for (const property in modalMessage) {
          modalData === `${property}` && (alertModalContent.innerText = `${modalMessage[property]}`);
        }
      };

      submit.setAttribute("data-modal", `${modalData}Apply`);
      confirmModal.classList.add("is-active");
      submit.addEventListener("click", openAlertModal);
    };

    const openAlertModal = () => {
      alertModal.classList.add("is-active");
      for (const property in modalMessage) {
        modalData === `${property}` && (alertModalContent.innerText = `${modalMessage[property]}`);
      }
    };

    // 적용, 완료
    if (modalData === "apply") {
      alertModal.classList.add("modal-apply");
      openAlertModal();
    }

    // 상품 순위 조회: 상품등록팝업 - 조회
    if (modalData === "searchItem") {
      const inputs = event.target.closest(".dialog");
      const input = inputs.querySelector("input");
      if (input.value === "") {
        const customModal = document.getElementById(modalData);
        customModal && customModal.classList.remove("is-active");
        alertModalContent.innerText = "상품 URL을 입력해주세요.";
        alertModal.classList.add("is-active");
      } else {
        document.querySelector(".search-item").classList.add("is-active");
      }
    }

    // 조회 목록화면에 상품 선택시 누르는 버튼들
    if (event.target.closest(".filters")) {
      const listItem = document.querySelector(".list-item");
      const checkboxes = listItem.querySelectorAll("input[type='checkbox']:checked");
      if (checkboxes.length === 0) {
        const customModal = document.getElementById(modalData);
        customModal && customModal.classList.remove("is-active");
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "소재를 선택해주세요.";
      } else {
        modalData === "deleteItem" && openConfirmModal();
        modalData === "ungroup" && openAlertModal();
      }
    }

    // 키워드등록/편집: 키워드추가
    if (modalData === "createKeyword") {
      const inputs = event.target.parentElement;
      const input = inputs.querySelector("input");
      if (input.value === "") {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "키워드를 입력해주세요.";
      } else {
        openAlertModal();
      }
    }

    // 키워드 트렌드 조회
    if (modalData === "searchKeyword") {
      const inputs = event.target.parentElement;
      const input = inputs.querySelector("input");
      if (input.value === "") {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "키워드를 입력해주세요.";
      }
    }

    // 키워드등록/편집: 선택삭제
    if (modalData === "deleteKeyword") {
      const list = document.querySelector(".modal-keyword .list");
      const checkboxes = list.querySelectorAll("input[type='checkbox']:checked");
      if (checkboxes.length === 0) {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "키워드를 선택해주세요.";
      } else {
        openConfirmModal();
      }
    }

    // 상품 순위 조회: 그룹편집팝업 - 그룹추가
    if (modalData === "createGroup") {
      if (event.target.previousElementSibling.value === "") {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "그룹명을 입력해주세요.";
      } else {
        openAlertModal();
      }
    }

    // 상품 순위 조회: 그룹편집팝업 - 선택삭제
    if (modalData === "deleteGroup") {
      const list = document.querySelector(".modal-edit-group .list");
      const checkboxes = list.querySelectorAll("input[type='checkbox']:checked");
      if (checkboxes.length === 0) {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "그룹을 선택해주세요.";
      } else {
        openConfirmModal();
      }
    }

    // 최저가 알림: 상품등록팝업 - 다음단계
    if (modalData === "createItemStep2") {
      const inputs = event.target.closest(".dialog");
      const input = inputs.querySelector("input");
      if (input.value === "") {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "상품명을 입력해주세요.";
      } else {
        document.querySelector(".create-item-step2").classList.add("is-active");
      }
    }

    // 최저가 알림: 상품등록팝업 - 조회
    if (modalData === "createItemStep3") {
      const inputs = event.target.closest(".dialog");
      const input = inputs.querySelector("input");
      if (input.value === "") {
        alertModal.classList.add("is-active");
        alertModalContent.innerText = "상품 URL을 입력해주세요.";
      } else {
        document.querySelector(".create-item-step3").classList.add("is-active");
      }
    }

    // 최저가 알림: 상품등록팝업 - 확인
    if (modalData === "createItemApply") {
      alertModal.classList.add("modal-apply");
      openAlertModal();
    }
  };

  // Basic Modal
  const modalButtons = document.querySelectorAll("[data-modal]");
  modalButtons.forEach(button => {
    button.addEventListener("click", openModal);

    // 알림설정
    if (button.nodeName === "OPTION") {
      button.parentElement.addEventListener("change", () => {
        if (button.selected) {
          alertModal.classList.add("is-active");
          alertModalContent.innerText = "알림설정이 완료되었습니다.";
        }
      });
    }
  });

  // Close Modal
  const closeModal = event => {
    const modal = event.target.closest(".modal");
    modal.classList.remove("is-active");
    modal.classList.contains("modal-apply");

    if (alertModal) {
      alertModal.classList.remove("is-active");
      alertModalContent.innerText = "";
    }
    if (confirmModal) {
      confirmModal.classList.remove("is-active");
      confirmModalContent.innerHTML = "";
    }

    modal.classList.contains("modal-apply") && initialize();
  };

  const closeButtons = document.querySelectorAll(".close");
  if (closeButtons) {
    closeButtons.forEach(close => {
      close.addEventListener("click", closeModal);
    });
  }
}
```