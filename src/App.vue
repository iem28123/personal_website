<script>
export default {
    data() {
      return {
        turn: 'X',
        board: [
          ['', '', ''],
          ['', '', ''],
          ['', '', '']
        ]
      }
  },

  methods: {
      handleClick(row, col) {
          const currCell = this.board[row][col]

          if (currCell == '') {
            this.board[row][col] = this.turn

          console.log("got here")

          if (this.turn == 'X') {
            this.turn = 'O'
          }

          else {
            this.turn = 'X'
        }
      }
    }
  }
}
</script>

<template>

    <h1>TicTacToe with VUE!</h1>

    <section>

      <p>
        <strong>LOREM</strong> ipsum dolor, sit amet consectetur adipisicing <i>ELIT</i>. Nemo aliquid, veritatis, labore debitis ut ipsam et officiis adipisci nostrum tempore quibusdam illum at perferendis sit dolores fugiat doloremque voluptates? Vero!
      </p>

      <p>
        <i>LOREM</i> ipsum dolor sit amet <strong>CONSECTETUR</strong> adipisicing elit. Non eveniet voluptas amet! Sequi, enim incidunt, nostrum eligendi eius esse, vel expedita obcaecati impedit praesentium voluptatem? Aspernatur sint explicabo adipisci quam.
      </p>

      <p>
        The <strong>tictactoe</strong> is the example used in class. Using a grid with lists to determine if the slot is not '' then replacing it with the current player's letter, X or O. It then updates the display accordingly. <i>Vue is awesome</i>.
      </p>

      <p>
        Both links required for this section are linked <i><strong>BELOW</strong></i>, they link to the <i>ABOUT PAGE</i> and <i>Resume</i>. Lorem ipsum dolor sit amet, consectetur adipisicing elit. Qui soluta, unde sunt esse totam modi? Itaque, accusantium illo. Similique culpa eos unde explicabo nesciunt voluptatem voluptates magnam porro eaque doloremque. <strong>Extra credit is cool</strong>.
      </p>

    </section>

    <nav>
      <a href="./about.html">About</a>
      
      <br></br>

      <a href="./resume.html">Resume</a>
    </nav>

    <section class="tictactoe">

    <h1>Play TicTacToe</h1>

	  <div id="turn">{{ turn.toUpperCase() }}'s turn!</div>

    <table>
		<tbody>

		  <tr v-for="(_, i) in 3" :key="i">
        <td v-for="(_, ii) in 3" :key="ii" @click="handleClick(i, ii)">

          {{ board[i][ii] }}

        </td>
		  </tr>

		</tbody>
	  </table>

    </section>
</template>

<style scoped>

td {
cursor: pointer;
border: 5px solid black;
width: 100px;
height: 100px;
font-size: 3em;
text-align: center;
font-family: sans;
}

td:nth-child(1) {
border-left: none;
}

td:nth-child(3) {
border-right: none;
}

tr:nth-child(1) > td {
border-top: none;
}

tr:nth-child(3) > td {
border-bottom: none;
}

#turn {
font-weight: bold;
text-transform: capitalize;
text-align: center;
font-size: 16pt;
color: white;
background-color: #7703c5;
width: 340px;
}

</style>
