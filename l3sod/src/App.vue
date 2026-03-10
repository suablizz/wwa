<script>
import Posts from './components/post.vue'

export default {
  components: {
    Posts
  },
  data() {
    return {
      posts: []
    }
  },
  mounted() {
    fetch("https://dummyjson.com/posts")
      .then(res => res.json())
      .then(data => {
        this.posts = data.posts
      })
  }
}
</script>

<template>
<div>
  <h1>Posts</h1>
  <Posts :posts="posts" />
</div>
</template>

