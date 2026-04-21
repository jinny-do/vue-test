<script setup>
import axios from "axios";
import { computed, ref } from "vue";

const data = ref([]);
const page = ref(1);
const authorHid = ref(false);
const keyword = ref("");
const flg = ref(false);

const getPicsum = async () => {
  flg.value = true;
  try {
    const baseUrl = `https://picsum.photos/v2/list`;

    const url = `${baseUrl}?page=${page.value}&limit=6`;
    const res = await axios.get(url);

    const newData = res.data.map((item) => ({
      ...item,
      checked: false, // 기본값은 체크 안 된 상태
      isFavorite: false, // [추가] 즐겨찾기 상태 (기본값은 false)
      chkDelete: false, // 삭제 체크
    }));

    data.value.push(...newData);

    page.value++;
  } catch (error) {
    console.log(error);
  } finally {
    flg.value = false;
  }
};

const resetPicsum = () => {
  data.value = [];
  page.value = 1;
  keyword.value = "";
  authorHid.value = false;
};

//computed
//어떤 값을 기반으로 결과를 계산해서 만들어주는 변수
// 그 값이 바뀌면 자동으로 다시 계산됨
const filteredList = computed(() => {
  if (!keyword.value.trim()) {
    return data.value; // 없으면 전체 출력
  }
  return data.value.filter((item) => {
    return item.author
      .toLowerCase()
      .includes(keyword.value.trim().toLowerCase());
  });
});

const selectImg = computed(() => {
  return filteredList.value.filter((item) => item.checked).length;
});

const selectAll = () => {
  data.value.forEach((item) => {
    return (item.checked = true);
  });
};

const clearAll = () => {
  data.value.forEach((item) => {
    return (item.checked = false);
  });
};

const selectDeleteAll = () => {
  data.value.forEach((item) => {
    return (item.chkDelete = true);
  });
};

const selectFavorites = computed(() => {
  return filteredList.value.filter((item) => item.isFavorite).length;
});

const deleteImg = (id) => {
  data.value = data.value.filter((item) => item.id !== id);
};

const deleteImgChk = () => {
  const hashChk = data.value.some((item) => item.chkDelete === true); // 체크 된 사진이 하나라도 있는지 확인
  if (!hashChk) {
    alert("선택된 사진이 없습니다");
    return;
  } else {
    data.value = data.value.filter((item) => item.chkDelete !== true);
  }
};
</script>

<template>
  <div class="search">
    <label for="authorSearch">작성자 검색</label>
    <input type="text" id="authorSearch" v-model="keyword" />

    <span> 선택된 사진 : {{ selectImg }}개</span>

    <span> 즐겨찾기 : {{ selectFavorites }}개</span>
  </div>

  <div class="author-hid search">
    <label for="authorShow">이름 숨기기</label>
    <input type="checkbox" id="authorShow" v-model="authorHid" />
  </div>

  <div class="choice-btn search">
    <button type="button" @click="selectAll">저장 사진 전체선택</button>
    <button type="button" @click="clearAll">저장 사진 전체해제</button>
  </div>

  <div class="delete-btn search">
    <button type="button" @click="selectDeleteAll">전체 삭제 사진 선택</button>
    <button type="button" @click="deleteImgChk">전체 삭제</button>
  </div>

  <div class="btnStyle">
    <button type="button" @click="getPicsum" :disabled="flg">사진 추가</button>
    <button type="button" @click="resetPicsum">리셋</button>
  </div>
  <div class="container">
    <div class="card" v-for="item in filteredList" :key="item.id">
      <div
        class="card-img"
        :style="{ backgroundImage: `url(${item.download_url})` }"
      ></div>
      <span v-if="!authorHid">{{ item.author }} : {{ item.id }}</span>
      <div class="save">
        <label :for="'saveImg' + item.id">사진 저장</label>
        <input
          type="checkbox"
          :id="'saveImg' + item.id"
          v-model="item.checked"
        />
      </div>
      <button type="button" @click="item.isFavorite = !item.isFavorite">
        {{ item.isFavorite ? "★ 즐겨찾기 취소" : "☆ 즐겨찾기" }}
      </button>
      <button type="button" @click="deleteImg(item.id)">사진 삭제</button>

      <div class="delete-chs">
        <label :for="'delete' + item.id">삭제 사진 선택</label>
        <input
          type="checkbox"
          :id="'delete' + item.id"
          v-model="item.chkDelete"
        />
      </div>
    </div>
    <div v-if="data.length === 0">사진이 없습니다.</div>
    <div v-if="data.length > 0 && filteredList.length === 0">
      검색 결과가 없습니다.
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.search {
  display: flex;
  gap: 20px;
  padding: 10px;
}
.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
}
.card {
  display: flex;
  flex-direction: column;
  gap: 15px;
  justify-content: space-between;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
.card-img {
  padding-top: 60%;
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}

.btnStyle {
  display: flex;
  gap: 20px;
  padding: 10px 20px;
}
</style>
