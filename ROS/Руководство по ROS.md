## Подготовка рабочего пространства

source /opt/ros/<ваш_дистрибутив>/setup.bash
mkdir -p /ros2_ws/src
cd /ros2_ws/src

## Создание проекта

ros2 pkg create --build-type ament_cmake my_cpp_pkg --dependencies rclcpp std_msgs

source /opt/ros/humble/setup.bash