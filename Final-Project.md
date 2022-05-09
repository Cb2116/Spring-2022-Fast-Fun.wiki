# [Unity Game](https://chengbo.itch.io/disco-universe-adventure)

In this game, the character keeps running forward. You just need to jump, squat, and shoot to avoid the claws on your way till you reach the finish line! The game will record the time you used. Let’s see how fast you can get to the finish line!!

<a href="https://drive.google.com/file/d/1bLNpqEGoKkTT3rNqHR_KR5LHGYZ2HujP/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/cover.png"></a>

# Physical Controller

I used a pressure sensor/Force Sensing Resistor (FSR) and a pair of gloves. These kitchen gloves are big enough so they are suitable for everyone. And it has a good thickness, which makes it easier to beat. Most important, the gloves have a two-layer surface, so I could easily insert the wires under the surface, keeping the look clean! I embedded the sensor into the glove and sewed a heart-shaped rough cloth on the surface to increase the receiving surface. When you clap, its value will increase, then it will output "A". Combined with Keyboard.h, the player in the game will also launch electro-optical attacks.

![](https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/IMG_6345.jpg)

<a href="https://drive.google.com/file/d/1OmEAeABqPKNpoGn-JBmz61uhH9sY2od4/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/IMG_6346.jpg"></a>

<a href="https://drive.google.com/file/d/1o9Zk_Ik9S7k_VVYJN_H_J0oGyBRguxjN/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/IMG_6347.jpg"></a>

# Iterations

Why would I change my yoga mat to gloves? Changed control Jump to control Attack? It's because I saw Xiangrui's belt project. I think her belt is more suitable as a controller for jumping and squatting! Finally, combined with Xiangrui's belt, which can synchronize real-life jumps and squats with in-game jumps and squats. Jumping and squats are enough to keep your feet busy, so I switched to gloves and got your hands waving too! [Xiangrui's Blog](https://ethereal-log-4da.notion.site/Final-6d36793f2338402c99a52dfb0190f484)

![](https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/WeChat_Image_20220324234112.jpeg)

![](https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/WeChat%20Image_20220502104616.jpg)

# User Test

In our first user test, we got these questions:

1. Jumping and squatting movements are easily confused by sensors.
2. Attacking and squatting are not too important as everything can be jumped over.
3. Not sure how to operate the game.

<a href="https://drive.google.com/file/d/1tauLOqEONOO68SmfsvR8rcWyXIZEvlKj/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/%E6%88%AA%E5%B1%8F2022-05-09%2001.35.33.png"></a>

<a href="https://drive.google.com/file/d/16qLY_cctVeJvz50C8apeXgXApLXie5_o/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/%E6%88%AA%E5%B1%8F2022-05-09%2001.36.46.png"></a>

So I adjusted the game scene again, added a part for users to test samples, and added some prompts on how to play the game. After improvements, our final version still had a problem: the target of the attack was not clear enough. We feel that this issue can be used to replace all obstructions in the scene with attackable objects when there is more time in the future!

<a href="https://drive.google.com/file/d/1fjJ0t34Hrprxl2Pt6mr7cGo1bqk0q7Ut/view?usp=sharing"><img src="https://github.com/Cb2116/Spring-2022-Fast-Fun/blob/main/images/%E6%88%AA%E5%B1%8F2022-05-09%2002.07.00.png"></a>