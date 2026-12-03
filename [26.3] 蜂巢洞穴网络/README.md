#### 目标效果

【少轩解说】这个世界想要取代玩家，成为活着的人。https://v.douyin.com/3ukNgTwfAkk/

| 目标效果 | ![](https://s41.ax1x.com/2026/12/03/pnvLYaF.jpg) |
| -------- | ------------------------------------------------ |

#### 整体思想

噪声太随机了，依靠噪声来计算主体形状很难得到想要的结构。所以需要一个可以固定出形状的算法。

点对点连接，包围出大小洞穴，类似于神经元细胞那样的结构。

#### 基本公式

三维 $L^p$ 球

$$
\begin{array}{l}
\left| x \right|^p+\left| y \right|^p+\left| z \right|^p=r^p\,\,\,\,\,\, p>0 \\
p<1\text{是星形},\ p=1\text{是菱形},\ p=2\text{是圆形},\ p\rightarrow \infty \text{是正方形}
\end{array}
$$

在mathematics里绘制图形：

```mathematica
p = 0.5;
ContourPlot3D[Abs[x]^p + Abs[y]^p + Abs[z]^p == 1, {x, -1, 1}, {y, -1, 1}, {z, -1, 1}]
```

#### 主体公式

$$
\left| \frac{x}{15}-1 \right|^p+\left| \frac{y}{15}+\frac{6}{15} \right|^p+\left| \frac{z}{15}-1 \right|^p\leqslant 1.6
$$

p的范围：[0.45, 0.7]

图形基准范围： $x\in \left[ 0,30 \right] ,\ y\in \left[ 9,-21 \right] ,\ z\in \left[ 0,30 \right]$ 

实际放缩倍率：x：2.2；y：1.5；z：2.2

#### 小洞口公式

$$
\left| \frac{\left| x-33 \right|}{22.5}-\frac{33}{22.5} \right|^p+\left| \frac{\left| y+9 \right|}{22.5}-1 \right|^p+\left| \frac{\left| z-33 \right|}{22.5}-\frac{33}{22.5} \right|^p\leqslant \left( \frac{r}{22.5} \right) ^p
$$

p的范围：[1.74, 2.4]

图形基准范围： $x\in \left[ 0,66 \right] ,\ y\in \left[ 13.5,-31.5 \right] ,\ z\in \left[ 0,66 \right]$ 

#### 公式图片

| ![](https://s41.ax1x.com/2026/12/03/pnvLXzn.png) | ![](https://s41.ax1x.com/2026/12/03/pnvLORs.jpg) |
| ------------------------------------------------ | ------------------------------------------------ |

#### 处理细节

**自然化**

对洞穴函数加入了抖动；整体与噪声结构取均值混合。

抖动噪声：

```json
{
  "base_amplitude": 0.9381732587751008,
  "base_octave": -6,
  "octave_count": 3
}
```

#### 测试

**编号 1**

种子：`-6769788451487906604`

坐标：`/tp @s 806.71 -8.00 451.67 -308.70 -12.30`

视频调节：`亮度：灰暗`

特征：一般能看到两层，高山下能看到三层

