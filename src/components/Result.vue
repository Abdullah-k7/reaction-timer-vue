<template>
  <div class="result">the score is : <span class="num">{{ score }}ms</span></div>
  <h1 class="runk"> {{ runk }} </h1>
</template>

<script>
export default {
  props: ["score"],
  computed: {
    runk() {
      if (this.score < 220) {
        return "Ninja Fingers !!";
      } else if (this.score < 360) {
        return "Could be better :)";
      } else {
        return "Turtle step :(";
      }
    }
  }
};
</script>

<style>
.result{
    margin-top:25px ;
    font-size: 16px;
}
.num{
    font-weight: bold;
    font-size: 18px;
    color: brown;
}
</style>
