HTML
-----
- 클래스명에 `modal`이 들어있고, 타입에 따라 클래스명 `modal-"name"`, `modal-confirm` 또는 `modal-alert`를 추가합니다.
  > 타입마다 모달 소스코드 구조가 달라서 부득이하게 3가지 타입의 모달이 구현되었습니다.
- 활성화 시, 자바스크립트를 작동하여 클래스명에 `is-active`가 추가되고, `::before` 선택자를 활용하여 배경을 어둡게 처리합니다.
  > 불필요하게 생겨나는 태그를 최소화하기 위하여 `::before` 선택자를 활용하였습니다.

### :sparkles: Normal 기본구조
```html
<div id="changeDetails" class="modal change-details">
  <div class="dialog">
    <header class="modal-header">
      <h3>모달 제목</h3>
      <div class="close"></div>
    </header>
    <div class="modal-content">
      <div class="list">
      </div>
    </div>
    <div class="buttons">
      <button class="btn-main close" type="button">닫기</button>
    </div>
  </div>
</div>
```
- id값을 추가하면 `dataset`을 활용하여, 해당 모달이 활성화되도록 합니다.

### :sparkles: Confirm Type
 ```html
<div class="modal modal-confirm">
  <div class="dialog">
    <header class="modal-header">
      <div class="close"></div>
    </header>
    <div class="modal-content"></div>
    <div class="buttons">
      <button class="btn-cancel close" type="button">아니오</button>
      <button class="btn-submit" type="button">예</button>
    </div>
  </div>
</div>
```
- 클래스명에 `modal-confirm`를 추가합니다.
   
      
### :sparkles: Alert Type
```html
<div class="modal modal-alert">
  <div class="dialog">
    <div class="modal-content"></div>
    <div class="buttons">
      <button class="btn-submit close" type="button">확인</button>
    </div>
  </div>
</div>
```
- 클래스명에 `modal-alert`를 추가합니다.
- 다른 모달 타입과는 달리 심플한 구조로 `modal-header`와 `아니오` 또는 `취소` 버튼 등이 없습니다.

Javascript
-----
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