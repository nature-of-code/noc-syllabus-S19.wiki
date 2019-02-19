## Assignment: Choose one or create your own.

### Continuing the "random" walk
* Rework your motion sketch from week 1 using vectors (`PVector` in Processing, `p5.Vector` in p5). Try incorporating the concept of _forces_ into the environment by affecting _only_ the acceleration. Create a formula for calculating a dynamic acceleration, one that changes over time based on any number of factors.  What happens if you make more than one object via an array.
* The `p5.Vector` class can be very useful expanding the random walk object to create fractal-like patterns. Two examples are [Diffusion Limited Aggregation](https://thecodingtrain.com/CodingChallenges/034-dla) and [Brownian Tree Snowflake](https://thecodingtrain.com/CodingChallenges/127-snowflake-brownian.html). Create your own variation of these patterns. What would happen if you added forces and acceleration?

### Forces
* Using forces, simulate a helium-filled balloon floating upward (and bouncing off the top of a window).  Can you add a wind force which changes over time, perhaps according to Perlin noise?
* Create an example where instead of objects bouncing off the edge of the wall, an invisible force pushes back on the objects to keep them in the window. Can you weight the force according to how far the object is from an edge, i.e. the closer it is, the stronger the force?   
* Create pockets of air resistance / friction in a p5 sketch. Try using circles instead of rectangles, i.e. pockets of mud (or ice).  What if you vary the strength (drag / friction coefficient) of each circle? What if you make some of them the opposite of drag—i.e., when you enter a given pocket you actually speed up instead of slow down?
* Research a force not covered in class and implement it as a vector.
* Use the concept of forces to visualize some input (could be data, literal example would be get windspeed online and translate to a wind force in p5, but feel free to think more abstractly)

### Attraction and Repulsion
* Build a sketch that has both "Particles" and "Attractors".  What if you make the Attractors invisible?  Can you create a pattern / design from the trails of objects moving around attractors?  See the [Metropop Denim project by Clayton Cubitt and Tom Carden](http://processing.org/exhibition/works/metropop/) for an example. I also [made this p5.js coding challenge video](https://thecodingtrain.com/CodingChallenges/056-attraction-repulsion.html) and corresponding [source code](https://editor.p5js.org/codingtrain/full/6WL2O4vq0) which you could use as a starting point.

### Cats
* Model the [terminal velocity of a cat](http://www.radiolab.org/story/94843-taking-plunge/).

### Directions
* Document your work on the web with a blog post link below.  
* Try to post by 10am the day of class if at all possible.
* Add a question below!

### Questions
* Equilibrium force? What's the quickest way? - Ayal
* Perlin-noise wind? - Ayal
* Using PoseNet, I am able to extract the nose's X value in [this sketch](https://editor.p5js.org/billythemusical/sketches/WJawNU4HM), adapted from the [ml5 example](https://ml5js.org/docs/posenet-webcam), BUT I can't get that X value into [my sketch](https://editor.p5js.org/billythemusical/sketches/ZilwkM0iH) and use it as a force on my Bubble objects :-1:... Can you help me over the edge?!
* How do we get our sketches to display nicely in web page blocks (so we don't have to use gifs or vids, etc.)?
* [FFT Spectrogram Example](https://musiclab.chromeexperiments.com/Spectrogram/) - BB


### Post your work
* Name -- [blog](blog url), [code](code url)
* Casey Conchinha -- [blog](https://wp.nyu.edu/cconch/2019/02/12/noc-week-2-forces-vectors/), [code](https://github.com/kcconch/Nature-of-Code/blob/master/chp01-vectors-02-bouncingball-vectors/src/ofApp.cpp)
* Jasper Wang -- [blog](https://medium.com/rui-wang/week-2-vector-and-force-af53d073c605), [code](https://github.com/soryone1/The-nature-of-code)
* Billy B -- [blog](https://billybennett.tv/nature-of-code/), [code](https://editor.p5js.org/billythemusical/sketches/dqpkDb0l0)
* Ayal -- [blog](http://www.ayalrosenberg.com/2019/02/12/heliforces/)
* Rui An -- [blog](https://wp.nyu.edu/ra2901/2019/02/12/week2-sprint-connected-organism/), [code](https://github.com/frankshammer42/blob_sketch_v0_modified)
* Yunze Shi -- [blog](http://wp.nyu.edu/yunze/2019/02/12/nature-of-code-2-force/), [code](https://editor.p5js.org/Yunze/sketches/1tic4Deio)
* Keunjung Bae --[blog](http://www.keunjungbae.com/2019/02/12/week-02/), [code](https://editor.p5js.org/katebae01/sketches/EYupN7CrQ)
* Aaron Moreno Ayala --[blog](https://aaronilai58052134.wordpress.com/2019/02/12/noc-week-3/), [code](https://editor.p5js.org/aaronilai/full/z4hr9Jgwf)
* Xiaotong -- [blog](http://xiaotong.hosting.nyu.edu/the-nature-of-code/tnoc-week2-random-walker/), [code](https://github.com/xiaotongMaxm/NatureofCode)
* Sachiko Nakajima -- [blog](http://sachikon.hosting.nyu.edu/itp/nature-of-code/class02-vector_force/), [code](https://editor.p5js.org/Sachiko-Nakajima/sketches/UPANNGusD)
* Eva Philips -- [blog](https://www.evaphilips.com/nature-of-code/2019/2/7/week-2-vectors-amp-forces), [code](https://github.com/evapphilips/NatureOfCode/tree/master/week2)
* Joey Lee -- [blog](https://github.com/sketchdujour/002-letterform-attractors), [visual](https://sketchdujour.github.io/002-letterform-attractors/)
* Tushar -- [blog](https://wp.nyu.edu/tushargoyal/2019/02/15/w2-random-walker-ii/) | [sketch](https://editor.p5js.org/asd0999/sketches/kXGNKu_FL)
* Lillian -- [blog](https://wp.nyu.edu/lillianritchie/2019/02/18/nature-of-code-week-2-vectors-and-forces/), [sketch](https://lillianritchie.github.io/nature-of-code/bouncyBob/), [code](https://github.com/lillianritchie/nature-of-code/tree/gh-pages/bouncyBob)
