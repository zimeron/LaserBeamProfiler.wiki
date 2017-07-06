Welcome to the LaserBeamProfiler wiki!


# What It Can Do #

The Laser Beam Profiler Code found in the *BeamProfiler.py* file streams video of incoming light captured by the Raspberry Pi PiNoIR v2 camera at low resolution, and is capable of high resolution snapshotting.

Video stream is by default set to 640x480, but is capable of up to 1920x1080 at decreasing framerate.  

Snapshots are taken at 3280 x 2464 (8MP), and the image greyscale image matrix is exported for light intensity comparison between pixels in the 1000 x 1000 square in the center of the detected area.  The matrix and image are truncated to reduce time/computational cost for writing the data to file.

# Features That May Be Useful/Projects For the Future #

Change image data to export into a data format that is open to manipulation (i.e. Excel/MatLab formats), rather than txt.

Allow for selection of area to capture in snapshot - difficulty encountered due to scaling of video to fit 800 x 400 Pi touchscreen.

Give easy-to-select options for zoom amount and snapshot resolution; currently hardcoded.

Show preview of area for snapshot capture prior to image capture for last-minute adjustments in laboratory settings.

