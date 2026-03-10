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
      <div class="stats">
        <span>Likes: {{ p.reactions?.likes || p.reactions }}</span>
        <span>Views: {{ p.views }}</span>
      </div>
      <router-link :to="'/post/' + p.id" class="read-more-btn">Read More</router-link>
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
  align-items: center;
}

.stats {
  display: flex;
  gap: 15px;
}

.read-more-btn {
  padding: 6px 12px;
  background: #42b983;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  font-size: 12px;
  transition: background 0.3s;
}

.read-more-btn:hover {
  background: #359268;
}
</style>

