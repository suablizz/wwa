<script>
export default {
  props: ["posts"]
}
</script>

<template>
<div class="feed">
  <div class="post" v-for="p in posts" :key="p.id">
    
    <div class="post-body">
      <h4>{{ p.title }}</h4>
      <p>{{ p.body }}</p>
    </div>

    <div class="post-footer">
      <span>Likes: {{ p.reactions?.likes || p.reactions }}</span>
      <span>Views: {{ p.views }}</span>
    </div>

  </div>
</div>
</template>

<style>
.feed {
  padding: 10px;
}

.post {
  background: white;
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 6px;
}

.post-body h4 {
  margin: 5px 0;
}

.post-body p {
  font-size: 14px;
}

.post-footer {
  margin-top: 5px;
  font-size: 12px;
  color: gray;
  display: flex;
  justify-content: space-between;
}
</style>

