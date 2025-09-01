<script setup>
import { ref } from 'vue'
import axios from 'axios'

const username = ref('')
const password = ref('')

const login = async () => {
    try {
        const response = await axios.post('http://localhost:8088/api/auth/login', {
            username: username.value,
            password: password.value
        })
        console.log('登录成功', response.data)
    } catch (error) {
        console.error('登录失败', error)
    }
}
</script>

<template>
<div class="login-container">
    <h1>欢迎登录该系统</h1>
    <form @submit.prevent="login" class="login-form">
        <input v-model="username" placeholder="请输入用户名" class="input-field" /><br />
        <input v-model="password" type="password" placeholder="请输入密码" class="input-field" /><br />
        <button type="submit" class="login-button">登录</button>
    </form>
</div>
</template>

<style scoped>
.login-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    background-color: #f5f5f5;
    font-family: Arial, sans-serif;
}

h1 {
    color: #333;
    margin-bottom: 20px;
}

.login-form {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 300px;
    padding: 20px;
    background: #fff;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.input-field {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 16px;
}

.login-button {
    width: 100%;
    padding: 10px;
    background-color: #007bff;
    color: #fff;
    border: none;
    border-radius: 4px;
    font-size: 16px;
    cursor: pointer;
    transition: background-color 0.3s;
}

.login-button:hover {
    background-color: #0056b3;
}
</style>