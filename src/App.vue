<template>
  <h1 class="title">Abd Rection Timer</h1>
  <button class="play" @click="start" :disabled="isplayed">play</button>
  <Block v-if="isplayed" :delay="delay" @end="endGame" />
  <Result v-if="showResolt" :score='score'/>
</template>

<script>
import Block from "./components/Block.vue";
import Result from "./components/Result.vue";
export default {
  name: "App",
  components: { Block, Result },
  data() {
    return {
      isplayed: false,
      delay: null,
      score: null,
      showResolt: false,
    };
  },
  methods: {
    start() {
      this.delay = 2000 + Math.random() * 5000;
      this.isplayed = true;
    },
    endGame(reaction) {
      this.score = reaction;
      this.isplayed = false;
      this.showResolt = true;
    },
  },
};
</script>

<style>
#app {
  width: 100%;
  height: 97vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  position: relative;
}
.title{
  position: absolute;
  top: 0px;
  width: fit-content;
  border-bottom: solid 2px #2c3e50;
  margin: 40px auto;
  text-align: center;
}
.play{
  padding: 10px 20px;
  font-size: 22px;
  font-weight: bold;
  color: #2c3e50;
  letter-spacing: 0.8px;
  width: fit-content;
  border-radius: 8px;
}
</style>
