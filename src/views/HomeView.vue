<script setup>
import VAchievements from "@/components/VAchievements.vue";
import VCallToAction from "@/components/VCall-To-Action.vue";
import VClients from "@/components/VClients.vue";
import VCustomer from "@/components/VCustomer.vue";
import VManage from "@/components/VManage.vue";
import VPromo from "@/components/VPromo.vue";
import VUnlock from "@/components/VUnlock.vue";
</script>

<template>
  <main>
    <VPromo />
    <VClients />
    <VManage />
    <VUnlock />
    <VAchievements />
    <VCustomer />
    <VCallToAction />
  </main>
</template>
