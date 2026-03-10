<script>
export default {
  props: {
    id: {
      type: [String, Number],
      required: true
    }
  },
  data() {
    return {
      post: null,
      loading: true,
      error: null
    }
  },
  mounted() {
    this.fetchPost()
  },
  methods: {
    fetchPost() {
      fetch(`https://dummyjson.com/posts/${this.id}`)
        .then(res => res.json())
        .then(data => {
          this.post = data
          this.loading = false
        })
        .catch(err => {
          this.error = 'Failed to load post'
          this.loading = false
        })
    }
  }
}
</script>

<template>
  <div class="post-detail">
    <router-link to="/" class="back-btn">← Back to Posts</router-link>
    
    <div v-if="loading" class="loading">Loading...</div>
    
    <div v-else-if="error" class="error">{{ error }}</div>
    
    <div v-else-if="post" class="post-content">
      <h1>{{ post.title }}</h1>
      <p class="body">{{ post.body }}</p>
      
      <div class="tags" v-if="post.tags && post.tags.length">
        <span v-for="tag in post.tags" :key="tag" class="tag">{{ tag }}</span>
      </div>
      
      <div class="reactions">
        <span> Likes: {{ post.reactions?.likes || 0 }}</span>
        <span> Dislikes: {{ post.reactions?.dislikes || 0 }}</span>
      </div>
      
      <div class="views">
        <span>Views: {{ post.views }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.post-detail {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
}

.back-btn {
  display: inline-block;
  padding: 10px 20px;
  background: #42b983;
  color: white;
  text-decoration: none;
  border-radius: 5px;
  margin-bottom: 20px;
}

.back-btn:hover {
  background: #359268;
}

.post-content {
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 20px;
}

.post-content h1 {
  margin-bottom: 15px;
  color: #333;
}

.body {
  font-size: 16px;
  line-height: 1.6;
  margin-bottom: 20px;
}

.tags {
  margin-bottom: 15px;
}

.tag {
  display: inline-block;
  background: #e0f7fa;
  color: #006064;
  padding: 5px 10px;
  border-radius: 15px;
  margin-right: 8px;
  font-size: 12px;
}

.reactions {
  display: flex;
  gap: 20px;
  margin-bottom: 10px;
}

.views {
  color: gray;
}

.loading, .error {
  text-align: center;
  padding: 40px;
}

.error {
  color: red;
}
</style>

