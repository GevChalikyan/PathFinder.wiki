# Architecture 🏗️
* ### Users
  * Users will be prompted to login with their information and data stored in a firebase server.
  * At the moment, there is no data associated with individual users, but there is room for growth:
    * User skill level could be recorded and their pathing be logged to train future models that will be able to provide more complex feedback and curate that feedback based on the users skill level.
* ### Machine Learning Model
  * Machine learning models will be using TensorFlow Lite models to run efficiently on mobile hardware.
    * Using [publicly available data](https://universe.roboflow.com/rock-climbing-9qwqx/annotated-hold-detection), we will be training a model of YOLO for quick and efficient object detection to locate holds.
    * An existing TensorFlow models used for body position tracking in order to follow the user's movements as they traverse the route.\
* ### Setup
  * As a mobile app, PathFinder will use the climber's phone aimed at their bouldering climb to observe and analyze the scene.
* ### Process
  * Observing the holds occupied the climber's hands and feet, PathFinder will identify any holds that may help summit the route.
  * If the user is observed to be idling, meaning that two or more limbs have not changed holds in a considerable amount of time, the application will proceed to communicate what it thinks are possible options available to the climber that they have not tried yet, assuming they exist.
* ### Feedback
  * Natural speech as text will be generated using OpenAI's API and converted to audible speech using the Google Cloud API.
    * This process will be done as the holds are recognized, on a shorter idle timer than actually giving the feedback, to ensure that feedback is seamlessly communicated.

## Diagram 📊
<p align="center">
  <img src="https://github.com/user-attachments/assets/83abbb07-fb89-43b8-bda6-efb5ae7c9e23" alt="Architecture Diagram"/>
</p>