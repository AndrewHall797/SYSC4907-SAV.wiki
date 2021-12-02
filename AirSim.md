
## Running the binaries
- Download the AirSim binaries from here: https://github.com/microsoft/AirSim/releases
- You can run the binaries with additional parameters/setting by running it from a .bat file
  - More details here: https://microsoft.github.io/AirSim/use_precompiled/

# Maps
## Coastal
- includes road signs, one single loop of road

## Neighborhood
- includes stop signs, simple intersections

## City
- includes cars, pedestrians, more complex road layouts, more complex intersections

# Sleep and Spin General Information

* A `spin()` or `sleep()` call is required for subscriber events to be processed

* `spin()` and `sleep()` run on the main thread of a node, while a Timer runs on a secondary thread

* `spin()` and `sleep()` serve the same purpose. The only difference is that sleep only applies for the given time amount

* If a node is a publisher and a subscriber, then spin() cannot be used as the publishers will never get a chance to publish. Instead, use a while loop that uses sleep. In that while loop publish as needed. This gives publishers and subscribers a chance to be processed

 Helpful comment about topic: https://www.reddit.com/r/ROS/comments/dvd7s5/what_is_the_proper_way_to_publish_and_subscribe/

