# Caster使用说明

## 前期准备

1. 一台装有ROS Kinetic的Ubuntu电脑一台，下文简称**外部PC**

2. 将网线连接到底盘的交换机上，并参考**Caster地址列表**，设置外部PC的IP地址

3. 使用PING指令，测试和Caster-PC的网络通信情况

   ```bash
   # 使用IP地址测试
   ping 192.168.33.5
   
   # 或者使用域名测试
   ping caster-pc.local
   ```

4. 设置外部PC的**~/.bashrc**文件，让外部PC使用Caster-PC的ROS Master

   ```bash
   echo 'export ROS_MASTER_URI="http://caster-pc.local:11311"' >> ~/.bashrc
   ```

5. 重新启动外部PC的Terminal

## ROS功能启动

1. 使用SSH登录到Caster的PC中，IP地址参考**Caster地址列表**

2. 运行如下代码，启动底盘控制程序

   ```bash
   roslaunch caster_base caster.launch
   ```

3. 底盘启动后，可以在外部PC中，运行如下指令，启动ROS诊断信息监控程序

   ```bash
   rosrun rqt_runtime_monitor rqt_runtime_monitor
   ```

4. 也可以在外部PC中，使用Rviz来查看Caster传感器的信息

   ```bash
   roslaunch caster_viz display.launch type:=view
   ```

## 手柄控制

Caster可以使用手柄进行遥控，具体的按键功能请参考**手柄按键定义**

1. 参考**ROS功能启动**，启动Caster的ROS功能

2. 将手柄连接至外部PC

3. 在外部PC中，运行如下指令，启动Caster的遥控程序

   ```bash
   roslaunch caster_teleop teleop.launch
   ```

4. 根据**手柄按键定义**，操控Caster进行移动

## 使用Caster进行建图

1. 参考**ROS功能启动**，启动Caster的ROS功能

2. 使用SSH登录Caster-PC，并执行如下指令

   ```bash
   roslaunch caster_navigation gmapping.launch
   ```

3. 在外部PC中，运行如下指令，启动建图界面

   ```bash
   roslaunch caster_viz display.launch type:=gmapping
   ```

4. 参考**手柄控制**，启动手柄遥控，操控Caster完成地图建立

5. 使用SSH登录Caster-PC，并执行如下指令保存地图

   ```bash
   # 进入caster_navigation的map文件夹，扫描后的地图推荐存放至此文件夹
   roscd caster_navigation/map
   
   # 使用map_saver保存地图
   rosrun map_server map_saver -f [地图名称]
   ```

## 定位导航功能

1. 参考**ROS功能启动**，启动Caster的ROS功能

2. 使用SSH登录Caster-PC，并执行如下指令，启动导航功能

   ```bash
   # 使用map_file参数指定要加载的地图，例如加载home地图
   roslaunch caster_navigation navigation.launch map_file:=$(rospack find caster_base)/map/home.yaml
   ```

3. 在外部PC中，运行Rviz

   ```bash  
   roslaunch caster_viz display.launch type:=navigation
   ```

4. 在Rviz中，设定机器人的初始坐标