<template>
  <div>
    <router-view></router-view>
    <van-tabbar v-model="active" route>
      <van-tabbar-item icon="home-o" to="/video">主页</van-tabbar-item>
      <van-tabbar-item icon="friends-o" to="/upload">发布</van-tabbar-item>

      <van-tabbar-item icon="setting-o" to="/my">{{ isLoggedIn ? "我的" :"未登录"}}</van-tabbar-item>
    </van-tabbar>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useUserStore } from '@/stores/index'
const active = ref(0)
const userStore = useUserStore()
const isLoggedIn = computed(() => userStore.isLoggedIn)
</script>

