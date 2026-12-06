<!DOCTYPE html>
<html lang="en-GB">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>ENG0018 Computer Laboratory 2026/27</title>
    <style>
:root {
    --navy: #092c59;
    --ink: #102c4e;
    --line: #315b83;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
    margin: 0;
    min-height: 100vh;
    padding-bottom: max(100px, 8vw);
    font-family: Georgia, 'Times New Roman', serif;
    color: var(--ink);
    background: linear-gradient(180deg, #a8d6f7 0%, #d8ecfc 40%, #c4e2f8 100%) fixed;
    isolation: isolate;
}
/* Decorative waves are behind the article, not over it. */
body::before {
    content: '';
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: -2;
    background:
        radial-gradient(ellipse 85% 38% at 28% 28%, #eaf6ff80 0 70%, transparent 70.5%),
        radial-gradient(ellipse 100% 48% at 69% 25%, #f0f8ff55 0 75%, transparent 75.5%);
}
body::after {
    content: '';
    position: fixed;
    inset: auto 0 0;
    height: 8vw;
    min-height: 65px;
    background: url('bridge_site_assets/bottom-waves.svg') no-repeat center bottom / 100% 100%;
    opacity: .75;
    pointer-events: none;
    z-index: -1;
}
/* Header text sits over the lower, faded part of the bridge photo. */
.site-header {
    position: relative;
    isolation: isolate;
    overflow: hidden;
    text-align: center;
    padding: 9.3vw 6.8% 0;
    margin: 0;
    color: var(--navy);
}
.bridge-banner {
    position: absolute;
    z-index: -1;
    inset: 0 0 auto;
    display: block;
    width: 100%;
    height: 17.5vw;
    margin: 0;
    object-fit: cover;
    object-position: center 58%;
    -webkit-mask-image: linear-gradient(to bottom, #000 0%, #000 48%, transparent 100%);
    mask-image: linear-gradient(to bottom, #000 0%, #000 48%, transparent 100%);
}
.site-header h1 {
    font-size: clamp(1.9rem, 3.15vw, 6rem);
    line-height: 1.12;
    margin: 0;
    color: var(--navy);
}
.site-header h2 {
    font-size: clamp(1.1rem, 1.8vw, 3.5rem);
    line-height: 1.2;
    margin: .65vw 0 0;
    color: var(--navy);
}
.site-header h2[style], .site-header .paper-title {
    font-family: Georgia, 'Times New Roman', serif !important;
    font-size: clamp(1.25rem, 2.05vw, 4rem);
    margin: 0;
}
.site-header hr {
    border: 0;
    border-top: 1px solid var(--line);
    margin: 1vw 0;
}
/* Navigation: centred, rather than stretched from edge to edge. */
.nav-buttons {
    position: sticky;
    top: 0;
    z-index: 10;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: stretch;
    gap: .8vw;
    margin: 0 auto 1.1vw;
    padding: .05vw 0 .25vw;
    width: 77.5%;
    background: transparent;
    border: 0;
}
.nav-buttons a {
    flex: 1 1 auto;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(180deg, #164d80, #082a52);
    color: white;
    text-decoration: none;
    text-align: center;
    font-family: Georgia, 'Times New Roman', serif;
    font-size: clamp(.95rem, 1.4vw, 3rem);
    font-weight: bold;
    line-height: 1.15;
    padding: .85vw 1.1vw;
    border-radius: .7vw;
    transition: background .2s ease, transform .2s ease;
}
.nav-buttons a:hover, .nav-buttons a:focus-visible {
    background: #1c5d91;
    transform: translateY(-2px);
}
/* Crucial fix: percentage width, not a narrow fixed-width wrapper. */
.main-content {
    width: 86.4%;
    max-width: none;
    margin: 0 auto;
    padding: 0;
}
.main-content > hr { display: none; }
.main-content h3 {
    color: var(--navy);
    font-size: clamp(1.55rem, 2.35vw, 4.5rem);
    line-height: 1.1;
    margin: 1vw 0 .5vw;
    padding: .85vw 0 0;
    border: 0;
    border-top: 1px solid var(--line);
    scroll-margin-top: max(90px, 5.5vw);
}
.main-content h3:first-of-type { border-top: 0; padding-top: 0; }
.section-text {
    max-width: none;
    margin: 0 0 1.1vw;
    color: var(--ink);
    text-align: left;
    font-size: clamp(1rem, 1.43vw, 3rem);
    line-height: 1.23;
}
.section-text p { margin: 0 0 .7em; }
.section-text p:last-child { margin-bottom: 0; }
/* Put the scour photo to the left and align it with the first paragraph. */
.paragraph-with-image {
    display: flex;
    align-items: flex-start;
    gap: 1.9vw;
    margin: .6vw 0 1.1vw;
}
.paragraph-with-image .section-text { flex: 1 1 0; min-width: 0; margin: 0; }
.paragraph-with-image .scour-image {
    order: -1;
    display: block;
    flex: 0 0 26.5%;
    width: 26.5%;
    max-width: 26.5%;
    height: auto;
    aspect-ratio: 2.65 / 1;
    object-fit: cover;
    border-radius: .65vw;
}
#chart_div { width: 100% !important; max-width: 900px; height: clamp(300px, 39vw, 600px) !important; margin: 1.5rem auto; }
#Reference_InText { white-space: pre-wrap; overflow-wrap: anywhere; font: inherit; font-size: clamp(1rem, 1.43vw, 3rem); }
#last-updated, #totalWordCount { text-align: center; margin: 1rem auto; color: var(--navy); }
button { border: 0; border-radius: 8px; padding: 8px 16px; background: var(--navy); color: #fff; cursor: pointer; }
button:hover { background: #1c5d91; }
table { border-collapse: collapse; width: 100%; margin: 20px 0; }
td, th { border: 1px solid #b4cde1; text-align: left; padding: 8px; }
tr:nth-child(even) { background: #d4e8f8; }
tr:nth-child(odd) { background: #eef7fd; }
@media (max-width: 760px) {
    body { padding-bottom: 85px; }
    .site-header { padding: 90px 5% 0; }
    .bridge-banner { height: 165px; object-position: center 55%; }
    .site-header h1 { font-size: clamp(1.5rem, 5vw, 2rem); }
    .site-header h2 { margin: 8px 0; }
    .site-header hr { margin: 12px 0; }
    .nav-buttons { width: 94%; gap: 6px; padding: 8px; margin-bottom: 15px; background: #cfe7f8ed; border-radius: 8px; }
    .nav-buttons a { flex: 1 1 28%; padding: 9px 6px; border-radius: 6px; font-size: .9rem; }
    .main-content { width: 90%; }
    .main-content h3 { margin: 18px 0 8px; padding-top: 12px; scroll-margin-top: 120px; }
    .section-text { line-height: 1.5; margin-bottom: 16px; }
    .paragraph-with-image { flex-direction: column; gap: 12px; margin: 12px 0 16px; }
    .paragraph-with-image .scour-image { flex: none; width: 100%; max-width: 100%; aspect-ratio: 2.65 / 1; border-radius: 8px; }
}
    </style>
</head>
<body>
    <header class="site-header">
        <img class="bridge-banner" src="bridge_site_assets/bridge-banner.png" alt="Wide view of a bridge over water">
        <h1>ENG0018 Computer Laboratory 2026/27</h1>
        <h2>Student URN: 6976021</h2>
        <hr>
        <h2 class="paper-title">Conference Paper: The structural problems with bridges over water</h2>
        <hr>
    </header>
    <nav class="nav-buttons" aria-label="Paper sections">
        <a href="#Abstract">Abstract</a>
        <a href="#Introduction">Introduction</a>
        <a href="#Scours">Scours</a>
        <a href="#Piers">Piers</a>
        <a href="#Natural">Environmental factors</a>
        <a href="#Reference">Reference</a>
    </nav>
    <main class="main-content">
        <h3 id="Abstract">Abstract</h3>
        <div id="Abstract_InText" class="section-text">
            <p>Bridges constructed over water face unique structural challenges compared to land-based crossings due to constant exposure to hydraulic forces and environmental stresses. This paper examines the critical factors affecting the structural integrity and longevity of over-water bridges. By evaluating these vulnerabilities alongside contemporary engineering countermeasures, this study illustrates how modern engineering ensures the safety, stability, and durability of aquatic infrastructure over its intended lifespan</p>
        </div>
        <h3 id="Introduction">Introduction</h3>
        <div id="Introduction_InText" class="section-text">
            <p>Bridges have long been vital to transportation, evolving from simple stone and timber spans into complex structures built for heavy modern loads. However, building bridges over water introduces distinct challenges compared to land-based structures. Submerged foundations and supporting pillars face constant exposure to flowing water, waves, and currents, leaving them vulnerable to erosion and scour alongside everyday stresses like heavy traffic, vibrations, and temperature fluctuations.</p>
            <p>This paper examines the primary factors affecting the structural integrity of aquatic bridges, focusing on hydraulic erosion, load-bearing capacity, thermal expansion, mechanical resonance, and pillar design. By analysing these challenges, this study explores how engineers ensure water-crossing bridges remain stable, durable, and safe throughout their lifespan.</p>
        </div>
        <h3 id="Scours">Scours</h3>
        <div class="paragraph-with-image">
            <div id="Scours_InText" class="section-text">
                <p>As bridges are made to be able to hold a large sum of weight, the pillars what are the main support of the bridges must be very durable to be able to maintain its strength and withstand erosion caused by the movement or sediment in the water. The most common reasons bridges fail is due to the scouring. Scouring is the removal of sediment from the banks of the floor and It can have huge effects of bridges structural integrity. A recent example of a bridge that collapses due to scouring is the Tadcaster bridge in North Yorkshire. There are 3 types: local, contractional and long-term.</p>
                <p>Local scour is the removal of around the pillar caused by accelerated water forming vortices patterns when contacting the pillars. This creates a powerful current that can expose the base foundations of the pillars.</p>
                <p>Contractional scours are more for bridges over a river that has fast moving water going through it. The fast-moving water goes from a wide flow area to a smaller one which creates more pressure and removes more ground sediment.</p>
                <p>Long-term scour is the gradual long-term lowering of banks rivers natural dynamics, human activities and stream changes. It slowly changes the depth of coverage that the sediment provides and exposes the foundations to get damaged.</p>
                <p>Due to these issues, engineers must build measures to prevent these factors creating a major structural issue. They can do this is numerous ways, examples being added physical barriers, flow modifications to redirect the rivers energy and built in preventions like deep driven foundations that pass the calculated potential scour depth.</p>
            </div>
            <img class="scour-image" src="bridge_site_assets/scour-pier.png" alt="Bridge pier standing in flowing water">
        </div>
        <div id="chart_div" role="img" aria-label="Pie chart of scour types"></div>
        <h3 id="Piers">Bridge structural piers</h3>
        <div id="Piers_InText" class="section-text">
            <p>Bridges that are located over water, must be prepared to be constantly under pressure from the strength of a water's current. Something very important that engineers must think deeply about, is what bridge piers to use to hold up the bridge. A bridge pier's main use is to hold the bridge up and take the load of as many cars as the bridge can hold; however, the piers must be specifically chosen depending on factors and limitations like cost, scour performance, and water depth. They are made with critical factors in mind to survive in the water. The main factors engineers consider are how well the piers cut through water, scour protection, and vessel collision protection. From my research, I found there are three types of piers that are primarily used for bridges over water.</p>
            <p>Circular or hammerhead piers are very reliable overall piers. They have a circular cross-section, which offers less resistance to water flowing from changing directions. This reduces the risk of scour by a large amount. This type of pier is best for moderate-depth water with strong currents. The cost, however, is moderate to high due to the heavy machinery required, such as marine drilling rigs.</p>
            <p>Pile bent piers are rows of slender piles made of materials like timber or steel, driven straight into the riverbed. They eliminate the need for concrete footings, which drastically decreases the price of pile bents. They are quick and cheap to put into place, but they must be used in shallow water. Pile bents also don’t have the best scour prevention and have a high probability of catching floating debris.</p>
            <p>Solid wall piers with cutwaters and caisson foundations are a popular combination for deep, fast-flowing water. They work by using their sheer mass to resist extreme lateral forces from currents or other natural effects. They are shaped like a ship's bow so that they cut through water effectively, giving them good scour resistance performance. However, due to the depth of the water they are most used in, they are very complex to put into place and take a lot of time, making them very expensive.</p>
        </div>
        <h3 id="Natural">Environmental factors</h3>
        <div id="Natural_InText" class="section-text">
            <p>Building a bridge over water also involves natural challenges that are more unpredictable, meaning engineers must prepare their designs to face them. One major factor is the climate and temperature of the location where the bridge is built. Reinforced concrete is a material that expands when heated and contracts when cooled. If not accounted for, this can cause severe structural cracks in the foundations and joints of the piers and bridge, which can lead to failure under pressure. A real example of this occurred in China in 2022, when a bridge buckled and collapsed during a heatwave due to the material expanding. Engineers combat this by using methods like expansion joints, which deliberately leave gaps to allow for expansion.</p>
            <p>Another naturally occurring effect engineers must be mindful of is mechanical resonance. This happens when an external force, such as wind, pushes the bridge in a steady rhythm, causing it to sway increasingly. This is a larger issue for bridges over wide bodies of water, as longer coastal bridges flex more easily and the unobstructed, steady winds create stronger gusts. An example of this was the Tacoma Narrows Bridge in Washington, USA, which collapsed due to strong, rhythmic winds. To prevent this from happening again, engineers use aerodynamic designs. These shapes break up the airflow, putting less force on the structure and reducing the sway of the bridge.</p>
        </div>
        <h3 id="Reference">Reference</h3>
        <pre id="Reference_InText">four four four four</pre>
    </main>
    <script src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        google.charts.load('current', { packages: ['corechart'] });
        google.charts.setOnLoadCallback(function () {
            drawChart();
            let resizeTimer;
            window.addEventListener('resize', function () {
                clearTimeout(resizeTimer);
                resizeTimer = setTimeout(drawChart, 150);
            });
        });
        function drawChart() {
            const data = google.visualization.arrayToDataTable([
                ['Scour type', 'Percentage'],
                ['Local', 65],
                ['Contractional', 30],
                ['Long-term', 5]
            ]);
            const options = {
                title: 'The percentage effects of each type of scours',
                backgroundColor: 'transparent',
                pieSliceTextStyle: { fontSize: 20, bold: true, color: 'white' },
                chartArea: { width: '90%', height: '80%' },
                fontName: 'Georgia'
            };
            const chart = new google.visualization.PieChart(document.getElementById('chart_div'));
            chart.draw(data, options);
        }
    </script>


    
<h3 id="Piers">Bridge structual piers</h3>
<div id="Piers_InText" class="section-text">    
    <p> Bridges that are located over water, must be prepared to be constantly under pressure from the strength of a water's current. Something very important that engineers must think deeply about, is what bridge piers to use to hold up the bridge.
    A bridge pier's main use is to hold the bridge up and take the load of as many cars as the bridge can hold; however, the piers must be specifically chosen depending on factors and limitations like cost, scour performance, and water depth. 
    They are made with critical factors in mind to survive in the water.
    The main factors engineers consider are how well the piers cut through water, scour protection, and vessel collision protection. From my research, I found there are three types of piers that are primarily used for bridges over water.</p>

    <p>Circular or hammerhead piers are very reliable overall piers. They have a circular cross-section, which offers less resistance to water flowing from changing directions. This reduces the risk of scour by a large amount.
    This type of pier is best for moderate-depth water with strong currents.
    The cost, however, is moderate to high due to the heavy machinery required, such as marine drilling rigs. </p>
    
    <p>Pile bent piers are rows of slender piles made of materials like timber or steel, driven straight into the riverbed. They eliminate the need for concrete footings, which drastically decreases the price of pile bents.
        They are quick and cheap to put into place, but they must be used in shallow water. Pile bents also don’t have the best scour prevention and have a high probability of catching floating debris.</p>

    <p>Solid wall piers with cutwaters and caisson foundations are a popular combination for deep, fast-flowing water. They work by using their sheer mass to resist extreme lateral forces from currents or other natural effects.
        They are shaped like a ship's bow so that they cut through water effectively, giving them good scour resistance performance.
        However, due to the depth of the water they are most used in, they are very complex to put into place and take a lot of time, making them very expensive. </p>
</div>


    
<h3 id="Natural">Enviromental factors</h3>
<div id="Natural_InText" class="section-text">    
    <p>Building a bridge over water also involves natural challenges that are more unpredictable, meaning engineers must prepare their designs to face them. One major factor is the climate and temperature of the location where the bridge is built.
        Reinforced concrete is a material that expands when heated and contracts when cooled. If not accounted for, this can cause severe structural cracks in the foundations and joints of the piers and bridge,
        which can lead to failure under pressure. A real example of this occurred in China in 2022, when a bridge buckled and collapsed during a heatwave due to the material expanding. Engineers combat this by using methods like expansion joints,
        which deliberately leave gaps to allow for expansion.</p>
    
    <p>Another naturally occurring effect engineers must be mindful of is mechanical resonance. This happens when an external force, such as wind, pushes the bridge in a steady rhythm, 
        causing it to sway increasingly. This is a larger issue for bridges over wide bodies of water, as longer coastal bridges flex more easily and the unobstructed, steady winds create
        stronger gusts. An example of this was the Tacoma Narrows Bridge in Washington, USA, which collapsed due to strong, rhythmic winds. To prevent this from happening again, engineers 
        use aerodynamic designs. These shapes break up the airflow, putting less force on the structure and reducing the sway of the bridge.</p>
</div>
    
    
<h3 id="Reference">Reference</h3>
    <pre id="Reference_InText">
four four four four
    </pre>

    
</div>

 <!-- <script src="background.js"></script> -->
    
</body>



<!-- //////////////////////////////////////////////////////////////////////////////// -->
  <!-- ////////////////////////////// Adding last update ////////////////////////////// -->
  <!-- //////////////////////////////////////////////////////////////////////////////// -->
    <!-- Last commit time display -->
<div id="last-updated">Loading last update time...</div>
<!-- Verify Button -->
<button onclick="verifyLastUpdatedTime()" style="display: block; margin: 10px auto; padding: 8px 16px;">
    Verify Last Modified Time
</button>
<script>
    async function getLastUpdatedTime() {
        const username = 'FEPSFY6976021';
        const repo = 'FY6976021';
       
        const url = `https://api.github.com/repos/${username}/${repo}/commits`;
        try {
            const response = await fetch(url, {
                method: 'GET',
                headers: {
                    'Accept': 'application/vnd.github.v3+json',
                }
            });
            if (!response.ok) {
                throw new Error(`Error fetching data: ${response.status} - ${response.statusText}`);
            }
            const commits = await response.json();
            if (commits && commits.length > 0) {
                const lastCommitDate = new Date(commits[0].commit.committer.date);
               
                // Displaying the time on load
                document.getElementById('last-updated').innerText = `Last Modified Time: ${lastCommitDate.toLocaleString()}`;
            } else {
                document.getElementById('last-updated').innerText = 'No commits found in the repository.';
            }
        } catch (error) {
            console.error('Error fetching the last updated time:', error);
            document.getElementById('last-updated').innerText = 'Error fetching update time. Please check the repository details.';
        }
    }
    // Function to verify the last update time by re-fetching it from the API
    async function verifyLastUpdatedTime() {
        document.getElementById('last-updated').innerText = 'Verifying...';
        await getLastUpdatedTime();
        alert("Last modified time has been successfully verified from GitHub API.");
    }
    // Initial load to display the time on page load
    window.onload = getLastUpdatedTime;
</script>


 <!-- //////////////////////////////////////////////////////////////////////////////// -->
  <!-- ////////////////////////////// Word count function ////////////////////////////// -->
  <!-- //////////////////////////////////////////////////////////////////////////////// -->
<!-- Placeholder for total word count -->
<p id="totalWordCount"></p>
<hr>
<script>
  // Function to calculate and display word count for a specified section
  function displayWordCount(sectionId, outputId) {
    // Get the text content from the specified section
    const text = document.getElementById(sectionId).textContent;
    // Split text into words based on spaces and filter out any empty strings
    const wordArray = text.trim().split(/\s+/);
    // Count the words
    const wordCount = wordArray.length;
    // Return the word count for summing purposes
    return wordCount;
  }
  // Function to calculate and display total word count from selected sections
  function displayTotalWordCount() {
    // Calculate word count for each section and accumulate the total
    const AbstractCount = displayWordCount("Abstract_InText");
    const IntroductionCount = displayWordCount("Introduction_InText");
    const ScoursCount = displayWordCount("Scours_InText");
    const PiersCount = displayWordCount("Piers_InText");
    const NaturalCount = displayWordCount("Natural_InText");
    // Calculate the sum of all selected sections
    const totalWordCount = IntroductionCount + ScoursCount + AbstractCount + PiersCount + NaturalCount;
    // Display the total word count
    document.getElementById("totalWordCount").innerText = `Total word count: ${totalWordCount}`;
  }
  // Run the function for specific sections and display total count when the page loads
  window.onload = displayTotalWordCount;
</script>

</html>



    <!--
old code i dont need but refer back to

    <table>
        <tr><th><h3>Content</h3></th></tr>
        <tr><td><a href="#Abstract">Abstract</a></td></tr>
        <tr><td><a href="#Introduction">Introduction</a></td></tr>
        <tr><td><a href="#Scours">Scours</a></td></tr>
        <tr><td><a href="#Piers">Piers</a></td></tr>
        <tr><td><a href="#Reference">Reference</a></td></tr>
    </table>

blue colour code if needed - 005A9C
-->
