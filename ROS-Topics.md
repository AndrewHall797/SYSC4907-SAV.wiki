# Old Topics

## controller: String
- Publishers:
  - controller.py: 
- Subscribers:
  - waypoint.py
  - obstacle_avoid.py
  - stop_detect.py
Role:
  - 


## request: String
- Publishers:
  - acc.py
  - lane_keep.py
  - way_point.py
  - obstacle_avoid.py
  - stop_detect.py
- Subscribers:
  - controller.py

## control/control: Control.msg
- Messages published here will directly affect car movement
- Publishers:
  - reactive_agent.py: (Any instance of Task, queue_size = 1)
- Subscribers:
  - handle_controls.py

## acc/throttle: Float64
- Publishers:
  - obstacle_avoid.py
  - waypoint.py
  - stop_detect.py
- Subscribers: NONE

## acc/brake: Float64
- Publishers:
  - ?obstacle_avoid.py
- Subscribers: NONE

## lka/steering: Float64
- Publishers:
  - obstacle_avoid.py
  - waypoint.py
  - acc.py
- Subscribers:
  - acc.py

## airsim/image_raw: sensor_msgs.msg.Image
- Publishers:
  - car_image_raw.py
- Subscribers:
  - lane_keep.py
  - stop_detect.py

## sensor/speed: Float64
- Publishers:
  - speedometer.py
- Subscribers:
  - acc.py

## airsimPose: geometry_msgs.msg.PoseStamped
- Publishers:
  - car_pose.py
- Subscribers:
  - trajectory.py

## waypoint: String
- Publishers:
  - trajectory.py
    - values: "Halt", "Reached"
- Subscribers:
  - waypoint.py


# Newly Added Topics (Pending?)

## sign_detection
- Publishers:
  - sign_detect.py
- Subscribers:
  - central_control.py

## steering
- Publishers:
  - cruise_control.py
  - lane_keep_assist.py
  - mapping_navigation.py
- Subscribers:
  - central_control.py

## throttling
- Publishers:
  - cruise_control.py
- Subscribers:
  - central_control.py

## braking
- Publishers:
  - cruise_control.py
- Subscribers:
  - central_control.py