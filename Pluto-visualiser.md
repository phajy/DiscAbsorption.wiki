I've created an example / template [Pluto.jl](https://plutojl.org) workbook that allows you to use sliders to explore model spectra. This might help find a good starting point for the optimiser, particularly when using a complex model. The workbook runs in a web browser.

I just realised that when you start Pluto the page in the browser has a "Getting started" section with some nice tutorials to learn the basics of Pluto in 10 minutes. I didn't spot that earlier!

The code is [`model_explorer.jl`](https://github.com/phajy/DiscAbsorption/blob/main/spectra-scripts/model_explorer.jl).

Here's an example of the output. In this case you can slide the various parameter bars and the plot gets automatically generated. Note that some cells have "eye" icons to the left that can be toggled to show / hide the code.

<img width="673" alt="image" src="https://github.com/user-attachments/assets/0da2de8d-5b14-4799-8fb5-8eb8cfe3316f" />

You can edit the example code to change parameter ranges, include new parameters, etc.