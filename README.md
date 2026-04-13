# Estimation of Comet's Orbital Period and Studying its Trajectory

This project analyzes comet trajectories using ephemeris data from NASA JPL Horizons. The code reads the downloaded data file, extracts heliocentric longitude, latitude, and distance, and converts them into Cartesian coordinates to plot the orbit around the Sun.

It then finds the minimum and maximum distance values to identify perihelion and aphelion. Using these, the semi-major axis is estimated and Kepler’s Third Law is applied to calculate the orbital period.

To use the code, download comet data from JPL Horizons in text format and place the file in the working directory. Update the file path in the script and run it. The code will generate trajectory plots and print perihelion, aphelion, semi-major axis, and orbital period.

This method works well for short-period comets but shows limitations for long-period or nearly open trajectories, highlighting the boundaries of simple physics-based estimation.
