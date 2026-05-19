<template>
  <div class="app">

    <h1>🧠 Memory Game by Jospin ✝</h1>

    <h2>Level: {{ levelText }}</h2>
    <h2>Score: {{ score }}</h2>

    <!-- LEVEL COMPLETE MESSAGE -->
    <div v-if="levelCompleted" class="message">
      🎉 Level Completed!

      <button v-if="level !== 'hard'" @click="nextLevel">
        🚀 Go to Next Level
      </button>

      <h3 v-else>
        🏆 You Finished All Levels!
      </h3>

    </div>

    <!-- GAME GRID -->
    <div class="grid">

      <div
        v-for="(card, index) in cards"
        :key="index"
        class="card"
        :class="{ flipped: card.flipped || card.matched }"
        @click="flipCard(card)"
      >

        <div class="front">❓</div>
        <div class="back">{{ card.value }}</div>

      </div>

    </div>

    <button @click="restart">
      🔄 Restart Level
    </button>

  </div>
</template>

<script>
export default {

  data() {
    return {

      level: "easy",

      emojis: {
        easy: ["🍎","🍌","🍇"],        // 3 pairs
        medium: ["🍎","🍌","🍇","🍓","🍒"], // 5 pairs
        hard: ["🍎","🍌","🍇","🍓","🍒","🍍","🥝"] // 7 pairs
      },

      cards: [],

      firstCard: null,
      secondCard: null,

      lockBoard: false,

      score: 0,

      levelCompleted: false

    }
  },

  computed: {

    levelText() {

      if(this.level === "easy") return "🟢 Easy"
      if(this.level === "medium") return "🟡 Medium"
      return "🔴 Hard"

    }

  },

  mounted() {
    this.startGame()
  },

  methods: {

    startGame() {

      let temp = []

      this.emojis[this.level].forEach(e => {
        temp.push({ value: e, flipped: false, matched: false })
        temp.push({ value: e, flipped: false, matched: false })
      })

      this.cards = temp.sort(() => Math.random() - 0.5)

      this.score = 0
      this.levelCompleted = false
      this.firstCard = null
      this.secondCard = null
      this.lockBoard = false

    },

    flipCard(card) {

      if(this.lockBoard || card.flipped || card.matched) return

      card.flipped = true

      if(!this.firstCard) {
        this.firstCard = card
        return
      }

      this.secondCard = card
      this.checkMatch()

    },

    checkMatch() {

      this.lockBoard = true

      if(this.firstCard.value === this.secondCard.value) {

        this.firstCard.matched = true
        this.secondCard.matched = true

        this.score++

        this.resetTurn()

        this.checkLevelWin()

      } else {

        setTimeout(() => {

          this.firstCard.flipped = false
          this.secondCard.flipped = false

          this.resetTurn()

        }, 700)

      }

    },

    resetTurn() {

      this.firstCard = null
      this.secondCard = null
      this.lockBoard = false

    },

    checkLevelWin() {

      if(this.score === this.emojis[this.level].length) {
        this.levelCompleted = true
      }

    },

    nextLevel() {

      if(this.level === "easy") {
        this.level = "medium"
      }

      else if(this.level === "medium") {
        this.level = "hard"
      }

      this.startGame()
    },

    restart() {
      this.startGame()
    }

  }

}
</script>

<style>

body {
  margin: 0;
  font-family: Arial;
  background: #0f172a;
  color: white;
}

.app {
  text-align: center;
  padding: 20px;
}

h1 {
  color: #38bdf8;
}

.grid {
  display: grid;
  grid-template-columns: repeat(4, 100px);
  gap: 15px;
  justify-content: center;
  margin-top: 30px;
}

.card {
  width: 100px;
  height: 100px;
  cursor: pointer;
  position: relative;
}

.card .front,
.card .back {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 30px;
  border-radius: 10px;
  transition: 0.4s;
  backface-visibility: hidden;
}

.card .front {
  background: #334155;
}

.card .back {
  background: #2563eb;
  transform: rotateY(180deg);
}

.card.flipped .front {
  transform: rotateY(180deg);
}

.card.flipped .back {
  transform: rotateY(0deg);
}

.message {
  margin: 20px;
  padding: 15px;
  background: #1e293b;
  border-radius: 10px;
}

button {
  margin-top: 20px;
  padding: 10px 20px;
  border: none;
  background: #22c55e;
  color: white;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background: #16a34a;
}

</style>