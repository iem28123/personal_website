<script>

export default {
    data() {
        return {
            info: {
                Contact: "You can contact me at [memejia@ksu.edu].",
                Education: "I have finished highschool and am now enrolled at Kansas State University.",
                "Work Experience": "I have worked with a couple game development companies and worked at Sprouts Farmers market. I have also run a couple of reselling businesses in highschool but did not continue.",
                Skills: ["Programming (Javascript, Python, LuaU, Java, HTML, CSS)", "Game Design", "Puzzles", "Gaming", "Baking"]
            }
        }
    }
}

</script>

<template>

    <h1 id="title">Resume Page with VUE!</h1>

    <section>

    <div class="container">

        <div class="item" v-for="(v, i) in info" :key="i">
            <h3>{{ i }}:</h3>

            <ul v-if="i === 'Skills'">

                <li v-for="(value, index) in v" :key="index">{{ value }}</li>

            </ul>

            <p v-else>{{ v }}</p>

        </div>

    </div>
    </section>

    <br></br>

    <section>

        <nav class="links">
        <a href="./index.html">Starting Page</a>
        </nav>

    </section>

</template>

<style scoped>

.container {
    display: flex;
    gap: 20px;
    align-items: center;
    justify-content: center;
}

.item {
    width: 200px;
    height: 200px;
}

#title {
    display: flex;
    justify-content: center;
    margin-bottom: 50px;
}

.links {
    display: flex;
    justify-content: center;
    margin-top: 150px;
    margin-bottom: 50px;
}

</style>