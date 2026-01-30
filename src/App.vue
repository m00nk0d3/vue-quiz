<script>
import Questions from "./components/Questions.vue";
import Result from "./components/Result.vue";
export default {
  name: "App",
  data() {
    return {
      questionsAnswered: 0,
      totalCorrect: 0,
      questions: [
        {
          q: "What is 2 + 2?",
          answers: [
            {
              text: "4",
              isCorrect: true,
            },
            {
              text: "3",
              isCorrect: false,
            },
            {
              text: "Fish",
              isCorrect: false,
            },
            {
              text: "5",
              isCorrect: false,
            },
          ],
        },
        {
          q: 'How many letters are in the word "Banana"?',
          answers: [
            {
              text: "5",
              isCorrect: false,
            },
            {
              text: "7",
              isCorrect: false,
            },
            {
              text: "6",
              isCorrect: true,
            },
            {
              text: "12",
              isCorrect: false,
            },
          ],
        },
        {
          q: "Find the missing letter: C_ke",
          answers: [
            {
              text: "e",
              isCorrect: false,
            },
            {
              text: "a",
              isCorrect: true,
            },
            {
              text: "i",
              isCorrect: false,
            },
          ],
        },
      ],
      results: [
        {
          min: 0,
          max: 2,
          title: "Try again!",
          desc: "Do a little more studying and you may succeed!",
        },
        {
          min: 3,
          max: 3,
          title: "Wow, you're a genius!",
          desc: "Studying has definitely paid off for you!",
        },
      ],
    };
  },
  components: {
    Questions,
    Result,
  },
  methods: {
    onQuestionAnswered(isCorrect) {
      if (isCorrect) {
        this.totalCorrect += 1;
      }
      this.questionsAnswered += 1;
    },
    resetQuiz() {
      this.questionsAnswered = 0;
      this.totalCorrect = 0;
    },
  },
};
</script>

<template>
  <transition name="fade" mode="out-in">
    <questions
      v-if="questionsAnswered < questions.length"
      :questions="questions"
      :questionsAnswered="questionsAnswered"
      @questionsAnswered="onQuestionAnswered"
    />
    <result v-else :results="results" :totalCorrect="totalCorrect" />
  </transition>
  <div class="ctr">
    <button
      type="button"
      class="reset-btn"
      @click="resetQuiz"
      v-if="questionsAnswered === questions.length"
    >
      Reset
    </button>
  </div>
</template>

<style scoped></style>
