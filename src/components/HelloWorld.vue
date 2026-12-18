<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const axiosUse = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000,
});

const email = ref("");
const password = ref("");
const errMsg = ref("帳號或密碼輸入錯誤");
const isLogIn = ref(false);
const signInCheck = ref(true);
const productList = ref([]);

// 登入處理
const handleLogIn = async () => {
  try {
    const res = await axiosUse.post("v2/admin/signin", {
      username: email.value,
      password: password.value,
    });

    signInCheck.value = true;

    const { token, expired } = res.data;

    // 將 token 存入 cookie
    document.cookie = `myToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;

    // 驗證登入
    loginCheck();
    await getProducts();
  } catch (error) {
    signInCheck.value = false;
    email.value = "";
    password.value = "";
  }
};

// 登入檢查 (用來決定是否切換到產品頁面)
const loginCheck = () => {
  const token = document.cookie
    .split("; ")
    .find((part) => part.startsWith("myToken="))
    ?.slice("myToken=".length);

  if (!token) {
    return;
  } else {
    // 登入成功
    isLogIn.value = true;
    // 讀取 token 做後面登入驗證
    axiosUse.defaults.headers.common.Authorization = token;
  }
};

// 取得產品
const getProducts = async () => {
  try {
    const API_PATH = import.meta.env.VITE_API_PATH;
    const product = await axiosUse.get(`v2/api/${API_PATH}/admin/products/all`);

    productList.value = Object.values(product.data.products);
  } catch (error) {
    document.cookie = `myToken=; max-age=0; path=/`;
    isLogIn.value = false;
  }
};

// 登出處理
const handleLogOut = async () => {
  try {
    await axiosUse.post("v2/logout");
  } catch (error) {
    console.log(error.message);
  } finally {
    // 登入狀態復歸
    isLogIn.value = false;
    signInCheck.value = true;

    // cookie 清除
    document.cookie = `myToken=; max-age=0; path=/`;

    // 欄位清空
    email.value = "";
    password.value = "";
  }
};

onMounted(async () => {
  // 頁面載入後，先檢查登入
  loginCheck();

  // 如果已經是登入狀態，就取得產品資料
  if (isLogIn.value) await getProducts();
});

// 產品列表篩選
const filterProduct = ref({});

// 產品詳細資訊顯示
const productShow = (id) => {
  filterProduct.value = {
    ...productList.value.filter((item) => item.id === id)[0],
  };
};
</script>

<template>
  <div class="container">
    <div
      class="row justify-content-center align-items-center min-vh-100"
      style="background-color: lightblue"
    >
      <div class="col-12 col-md-8 col-lg-6" v-if="!isLogIn">
        <h1 class="text-primary">登入</h1>
        <h6 v-if="!signInCheck" style="color: red">{{ errMsg }}</h6>
        <form
          class="m-auto border border-dark p-2 d-flex flex-column gap-2"
          id="signin"
          @submit.prevent="handleLogIn"
        >
          <label for="email" class="form-label">帳號</label>
          <input
            type="email"
            id="email"
            placeholder="請輸入信箱"
            v-model="email"
            class="form-control"
            autofocus
            required
          />
          <label for="password" class="form-label">密碼</label>
          <input
            type="password"
            id="password"
            placeholder="請輸入密碼"
            v-model="password"
            class="form-control"
            required
          />
          <button type="submit" class="btn btn-primary">登入</button>
        </form>
      </div>
      <div v-else>
        <button
          type="button"
          class="btn btn-danger mt-2 d-block ms-auto"
          @click="handleLogOut"
        >
          登出
        </button>
        <h1 style="color: blue">產品列表</h1>
        <table v-if="productList.length">
          <thead>
            <tr>
              <th>產品名稱</th>
              <th>原價</th>
              <th>售價</th>
              <th>是否啟用</th>
              <th>產品詳細資訊</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in productList" :key="item.id">
              <td>{{ item.title }}</td>
              <td>{{ item.origin_price }}</td>
              <td>{{ item.price }}</td>
              <td :style="{ color: item.is_enabled ? 'green' : 'red' }">
                {{ item.is_enabled ? "啟用" : "未啟用" }}
              </td>
              <td>
                <button type="button" @click="productShow(item.id)">
                  詳細資訊
                </button>
              </td>
            </tr>
          </tbody>
        </table>

        <p v-else>資料讀取中...</p>

        <div
          v-if="filterProduct.id"
          class="productInfo"
          style="display: flex; flex-direction: column"
        >
          <div class="baseInfo" style="display: flex">
            <div>品名：{{ filterProduct.title }}</div>
            <div>分類：{{ filterProduct.category }}</div>
          </div>
          <div class="description" style="display: flex">
            {{ filterProduct.description }}
          </div>
          <div class="price" style="display: flex">
            <div>原價：{{ filterProduct.origin_price }}</div>
            <div>售價：{{ filterProduct.price }}</div>
            <div>數量：{{ filterProduct.num }}</div>
          </div>
          <div class="img" style="display: flex">
            <div class="main">
              <img :src="filterProduct.imageUrl" alt="product_mainPic" />
            </div>
            <div class="second" style="display: flex; flex-direction: column">
              <div class="pic">
                <img
                  :src="filterProduct.imagesUrl?.[0]"
                  alt="product_secPic1"
                />
              </div>
              <div
                class="pic"
                :style="{
                  visibility: filterProduct.imagesUrl?.[1]
                    ? 'visible'
                    : 'hidden',
                }"
              >
                <img
                  :src="filterProduct.imagesUrl?.[1]"
                  alt="product_secPic2"
                />
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
table {
  border: 2px solid black;
  border-collapse: collapse;
  margin: 50px 0;
}
table thead tr th,
div {
  border: 2px solid black;
  font-size: 20px;
  text-align: center;
}
table tbody tr td {
  padding: 10px;
  border: 2px solid black;
  font-size: 20px;
  font-weight: 500;
}
button {
  border-radius: 10px;
  padding: 10px 20px;
  font-size: 20px;
  font-weight: bold;
}

.productInfo {
  margin-bottom: 50px;
}

.baseInfo > div,
.price > div {
  flex: 1;
  min-width: 0;
}
.description {
  justify-content: center;
}
.img {
  display: flex;
  height: 400px;
  gap: 12px;
}

.main {
  flex: 2;
  min-width: 0;
}

.second {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.second .pic {
  flex: 1;
  min-height: 0;
}

.img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
</style>
