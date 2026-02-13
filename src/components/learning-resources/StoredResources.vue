<template>
    <ul>
        <learning-resource
            v-for="res in resource"
            :key="res.id"
            :res="res"
        ></learning-resource>
    </ul>
</template>

<script>
import LearningResource from './LearningResource.vue';

export default {
    components: {
        LearningResource
    },
    inject: [ 'resource' ],
}

</script>

<style scoped>
ul {
  list-style: none;
  padding: 0;
  margin: auto;
  max-width: 40rem;
}
</style>