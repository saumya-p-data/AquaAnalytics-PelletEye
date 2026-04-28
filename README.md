# PelletEye - A study on fish feeding and ocean currents

Since moving to Bergen, I have been surrounded by the aquaculture industry, which has sparked my curiosity about how data is used to manage sea sites. With my background in Bioinformatics, I wanted to see if I could use my personal learning time to explore a topic I’ve heard much about: the relationship between ocean currents and feeding. This project is my way of practicing how to use data to understand when environmental conditions might make feeding more challenging.

### Why I started this project
As I've been learning about the Norwegian salmon industry, I found it fascinating that feed is such a major part of the operations. Since I am new to the field, I was curious: how do environmental factors like currents actually affect the feeding process?
I know that industry leaders like Mowi already have very advanced systems for this, but I wanted to try and build my own simplified version as a learning exercise. I created this 'Digital Pilot' prototype to practice how a data analyst might help a site manager by linking water speed to feeding decisions. For me, this project was a way to bridge my background in biology with the technical skills I am developing in SQL and Python.

### The tools I used
- **Languages:** Python (Pandas, Numpy, Matplotlib)
- **Database:** SQL (SQLite3)
- **Environment:** VS Code / Jupyter Notebooks
- **Core Concepts:** Multi-modal data joining, relational database architecture, and AI-agent simulation.

### My process
1. **Setting up the data:** I created a local database to simulate a real sea site. I made sure to include things like water speed (measured in knots), pellet sinking rates, and fish hunger levels.
2. **Finding the "Danger Zone":** I used SQL to link these different sources together so I could see exactly how the water speed affects the food waste.
3. **Building a Helper:** I wrote a small AI-style tool that gives advice in plain English, like "Current too high, please pause feeding."

### What I found
After looking at the results, I found that **2.3 knots** is the "tipping point." Once the water moves faster than that, waste goes up by about 35% because the pellets drift out of the pen too quickly. My analysis shows that the best "Goldilocks Zone" for feeding is when the current is between 0.8 and 1.5 knots.

### View the project
You can see my full step-by-step code and the charts I made in my notebook here:
[Link to my notebook: pelleteye.ipynb](./pelleteye.ipynb)

---
*Note: This is a personal research project I made to practice my skills in SQL and Python. I used simulated data to explore how these tools can solve real-world problems in the aquaculture industry.*
