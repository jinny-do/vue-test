<script setup>
import { ref } from "vue";
import axios from "axios";

// 0. 새로운 vue프로젝트 생성
//   - 프로젝트명: vue-test
//   - 프로젝트는 workspace 디렉토리에 생성

// 1. 페이지 처음 로드시 카드는 아무것도 없습니다.

// 2. 다음 버튼을 누르면 다음 페이지를 3개 가져옵니다.
// 	1-1. 다음 페이지를 가져올 때 기존 데이터는 지워지지 않습니다.
// 	1-2. 새로 가져온 데이터는 가장 뒤에 순서대로 삽입됩니다.

// 3. 리셋 버튼을 누르면 모든 카드가 초기화 됩니다.
// 	2-1. 리셋 후 다음 버튼을 누르면 첫 페이지부터 불러옵니다.

// 4. 사용하는 API는 아래와 같습니다.
// 	- baseURL: https://picsum.photos/v2/list
// 	- paramers:
// 	  - page: number
// 	  - limit: number
const data = ref([]);
const page = ref(1);
const loading = ref(false);

async function getPicsum() {
  loading.value = true; // 못누름 상태
  try {
    const baseUrl = `https://picsum.photos/v2/list`;

    const url = `${baseUrl}?page=${page.value}&limit=3`;
    const res = await axios.get(url);
    console.log(res);

    data.value.push(...res.data);

    page.value++;
  } catch (err) {
    console.log(err);
  } finally {
    loading.value = false;
  }
}

function resetPicsum() {
  data.value = [];
  page.value = 1;
}
</script>

<template>
  <div class="btn-style">
    <button
      type="button"
      @click="getPicsum"
      :disabled="loading"
      class="btn btn-next"
    >
      다음
    </button>
    <button type="button" @click="resetPicsum" class="btn btn-reset">
      리셋
    </button>
  </div>

  <div class="container">
    <div class="card" v-for="item in data" :key="item.id">
      <div
        class="card-img"
        :style="{ backgroundImage: `url(${item.download_url})` }"
      ></div>
      <span>{{ item.id }} : {{ item.author }}</span>
    </div>
  </div>
</template>

<style scoped>
.container {
  padding: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
}

.card {
  display: flex;
  flex-direction: column;
  gap: 10px;
  justify-content: space-between;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card-img {
  padding-top: 60%;
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}

.btn-style {
  display: flex;
  justify-content: center;
  padding: 10px;
  gap: 20px;
}

.btn {
  padding: 10px 20px;
  border-radius: 100px;
  font-size: 20px;
}

.btn-next:hover {
  background-color: #2fca5d;
  transition: all 0.3s;
}

.btn-reset:hover {
  background-color: #fc4b4b;
  transition: all 0.3s;
}
</style>
