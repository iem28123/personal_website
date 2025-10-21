<script>
export default {
    data() {
        return {
            items: ["Code Geass", "Eighty-Six", "Steins Gate", "Persona", "Deepwoken"],
            favoriteSite: "https://www.youtube.com/",
            image: "https://s3.amazonaws.com/rails-camp-tutorials/blog/programming+memes/programming-or-googling.jpg",
            resourceLink: "https://www.youtube.com/embed/lfmg-EJ8gm4?"
        }
    },
}
</script>

<template>
    <h1>About Page with VUE!</h1>

    <section>

        <h3>Favorite Shows and Games:</h3>

        <ol>
            <li v-for="(_, i) in items.length" :key="i">
                {{items[i]}}
            </li>
        </ol>

    </section>

    <section>

        <a :href="favoriteSite" target="_blank">
            [<strong>CLICK ME</strong>] - My favorite site!
        </a>

        <img :src="image"></img>

        <iframe :src="resourceLink" allowfullscreen></iframe>


    </section>

    <br></br>

    <nav>
      <a href="./index.html">Starting Page</a>
    </nav>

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

img {
    display: block;
    margin-top: 20px;
    margin-bottom: 20px;
}

</style>
