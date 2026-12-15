<script setup>
import { ref } from "vue";
import axios from "axios";

const axiosUse = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000,
});

const email = ref("");
const password = ref("");

// 登入處理
const handleLogIn = async () => {
  try {
    const res = await axiosUse.post("v2/admin/signin", {
      username: email.value,
      password: password.value,
    });
    console.log(res.data);
  } catch (error) {
    console.log(error.message);
  }
};

const isLogIn = ref(false);
</script>

<template>
  <div class="container">
    <div
      class="row justify-content-center align-items-center vh-100"
      style="background-color: lightblue"
    >
      <div class="col-12 col-md-8 col-lg-6">
        <h1 text-primary>登入</h1>
        <form class="m-auto border border-dark p-2 d-flex flex-column gap-2">
          <label for="email" class="form-label">帳號</label>
          <input
            type="email"
            id="email"
            placeholder="請輸入信箱"
            v-model="email"
            class="form-control"
          />
          <label for="password" class="form-label">密碼</label>
          <input
            type="password"
            id="password"
            placeholder="請輸入密碼"
            v-model="password"
            class="form-control"
          />
          <button type="button" class="btn btn-primary" @click="handleLogIn">
            登入
          </button>
        </form>
      </div>
    </div>
  </div>
</template>
