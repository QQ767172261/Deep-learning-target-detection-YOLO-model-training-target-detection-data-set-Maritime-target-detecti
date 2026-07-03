代码示例，仅供参考学习使用。


1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/31f9176af6cf4a838661be5cca3c2ab3.png)

数据集文字描述：

Singapore Maritime Dataset (SMD) 数据集
6350张 yolov11标注

SMD数据集背景为海洋的舰船数据集

SMD十类，可分为五大部分：
船舶：渡船(Ferry-1)，轮船/大船(Vessel/ship-3)，快艇(Speed Boat-4)，小船(Boat-5)，皮划艇(Kayak-6)，帆船(Sail boat-7)浮标(Buoy-2)游泳者(Swimming Person-8)
飞鸟/飞机(Flying bird/plane-9)
其它(Other-10)


**数据集表格描述：**

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/533d0cfbab1047a39ccead09af64548f.png)



### 🌊 Singapore Maritime Dataset (SMD) 数据集 描述表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | Singapore Maritime Dataset (SMD) |
| **图像总数** | **6,350 张** |
| **标注格式** | YOLO 格式（假设为 `yolov11` 应为笔误，实际应为 YOLOv5/v7/v8 支持的标准格式） |
| **目标类别数** | **10 类** |
| **图像背景** | 海洋/海上环境（新加坡海域无人机航拍） |
| **图像来源** | 
| **标注方式** | 边界框（Bounding Box）标注，每张图像包含一个或多个标注对象 |
| **发布单位** | 新加坡科技研究局（A\*STAR）或相关研究机构（常用于海事AI研究） |
| **主要特点** | - 弱小目标多（远距离船只、浮标等）<br>- 海面反光、波浪干扰<br>- 目标尺度变化大<br>- 多类海上活动目标共存 |

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/869318f962894957a0f441554b72050a.png)

### 🧩 目标类别明细表

| **类别ID** | **英文名称** | **中文名称** | **说明** |
|-----------|------------------------|------------------------|----------------------|
| 1 | Ferry | 渡船 | 中型客运船只，常在固定航线运行 |
| 2 | Buoy | 浮标 | 海上导航或监测用浮标，尺寸小，易受波浪影响 |
| 3 | Vessel / Ship | 轮船 / 大船 | 大型货轮、油轮等远洋船舶 |
| 4 | Speed Boat | 快艇 | 高速行驶的小型机动艇 |
| 5 | Boat | 小船 | 一般非机动或小型机动渔船 |
| 6 | Kayak | 皮划艇 | 人力划行的小型水上载具 |
| 7 | Sail Boat | 帆船 | 利用风力航行的船只，具明显帆体结构 |
| 8 | Swimming Person | 游泳者 | 海中游泳人员，目标极小，安全监控重点 |
| 9 | Flying Bird / Plane | 飞鸟 / 飞机 | 空中飞行物，常作为干扰项或需识别的空中目标 |
| 10 | Other | 其它 | 未归类的海上物体或难以识别的目标 |

> ✅ 总类别数：**10 类**

![---](https://i-blog.csdnimg.cn/direct/314f4b72aa50442a89ffc164cc7f0197.png)


### 📁 推荐 YOLO 配置文件 `smd.yaml`

```yaml
# smd.yaml
path: ./datasets/smd
train: ./images/train
val: ./images/val

# 类别数量
nc: 10

# 类别名称（按ID顺序）
names:
  - ferry               # 渡船
  - buoy                # 浮标
  - vessel              # 轮船/大船
  - speed_boat          # 快艇
  - boat                # 小船
  - kayak               # 皮划艇
  - sail_boat           # 帆船
  - swimming_person     # 游泳者
  - flying_bird_plane   # 飞鸟/飞机
  - other               # 其它
```

---

### 🌐 主要应用领域

| **应用领域** | **具体用途** |
|-------------|--------------|
| 🚢 **海上交通监控** | 实时检测各类船舶，辅助海事管理、航道调度与碰撞预警 |
| 🛟 **海上搜救（SAR）** | 检测游泳者、皮划艇、小船等弱势目标，提升救援效率 |
| 🌊 **海洋环境监测** | 识别非法捕捞、漂浮物、浮标状态等，支持生态保护 |
| 🛰️ **无人机智能巡检** | 用于无人机自动识别海上目标，实现无人值守监控 |
| 🔍 **小目标检测研究** | 因大量弱小目标存在，广泛用于小目标检测算法 benchmark（如 YOLO-S、Tiny-DSOD 等） |
| 🛡️ **边境与港口安防** | 检测非法入侵船只、可疑飞行物，保障港口与领海安全 |
| 📊 **地理空间分析与制图** | 支持海上设施分布统计、航道使用分析等GIS应用 |

---

### ✅ 数据集优势

-  
- ✅ 多类目标共存，贴近复杂海上环境  
- ✅ 包含极小目标（如浮标、游泳者），挑战性强  
- ✅ 开放用于学术研究，推动海事AI发展  

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f48c2c9c801d4281bd8d61a848954a0f.png)


---

### ✅ SMD 数据集类别分布统计表

| 序号 | 中文名称 | 英文名称 | YOLO ID | 样本数量 | 说明 |
|------|----------|-----------|---------|------------|------|
| 1 | 船舶 | Ferry | 0 | 34,597 | 大型渡船，常见于港口与航线 |
| 2 | 其他 | Other | 9 | 6,412 | 杂项物体，如漂浮物、垃圾等 |
| 3 | 渡船 | Vessel/Ship | 2 | 2,237 | 大型轮船或货轮 |
| 4 | 快艇 | Speed Boat | 3 | 2,227 | 高速小型船只，常用于巡逻或快运 |
| 5 | 皮艇 | Kayak | 5 | 865 | 人力划桨小艇，通常单人使用 |
| 6 | 浮标 | Buoy | 1 | 750 | 水上导航标志，用于标记航道 |
| 7 | 帆船 | Sail Boat | 6 | 616 | 带帆的船只，多见于休闲活动 |
| 8 | 船 | Boat | 4 | 382 | 通用小型船只，非特指 |
| 9 | 飞鸟飞机 | Flying Bird/Plane | 8 | 231 | 空中飞行物，包括鸟类和小型飞机 |



---

### 📊 类别分布可视化说明

| 类别 | 数量 | 占比（估算） | 分布特点 |
|------|------|---------------|-----------|
| 船舶 (Ferry) | 34,597 | ~72% | 最主要目标，占绝大多数 |
| 其他 (Other) | 6,412 | ~13% | 第二大类，泛化性强 |
| 渡船 (Vessel/Ship) | 2,237 | ~5% | 大型船只，重要检测对象 |
| 快艇 (Speed Boat) | 2,227 | ~5% | 与渡船接近，高速移动目标 |
| 皮艇 (Kayak) | 865 | ~2% | 小目标，易漏检 |
| 浮标 (Buoy) | 750 | ~2% | 固定目标，用于辅助导航 |
| 帆船 (Sail Boat) | 616 | ~1.3% | 小众但具有挑战性 |
| 船 (Boat) | 382 | ~0.8% | 通用类，可能包含多种类型 |
| 飞鸟飞机 | 231 | ~0.5% | 极少出现，高空目标 |

---

### 🔍 分析建议

1. **数据不平衡问题显著**  
   - `船舶 (Ferry)` 占总量 **72%**，而 `飞鸟飞机` 仅占 **0.5%**
   - 训练时需注意 **小样本类别** 的权重设置，例如：
     ```python
     # 在 YOLOv8 中设置类别权重
     model.train(weights='yolov8m.pt', 
                 data='data.yaml',
                 cls_weights=[1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0],
                 # 可手动提升稀有类权重，如飞鸟飞机设为 5.0
                 )
     ```

2. **小目标检测挑战大**  
   - `皮艇 (Kayak)`、`浮标 (Buoy)`、`飞鸟飞机` 属于 **小尺寸目标**
   - 推荐策略：
     - 使用 **高分辨率输入**（如 800x800）
     - 启用 **mosaic & mixup** 增强
     - 添加 **copy_paste** 数据增强（尤其对小目标有效）

3. **类别命名建议统一**  
   - 原始标签可能存在歧义，在 `data.yaml` 中使用清晰命名：
     ```yaml
     names:
       - ferry
       - buoy
       - vessel_ship
       - speed_boat
       - boat
       - kayak
       - sail_boat
       - swimming_person
       - flying_bird_plane
       - other
     ```

---



### 数据集概述

- **名称**: Singapore Maritime Dataset (SMD)
- **图片数量**: 6350张
- **标注格式**: YOLOv11 标注格式
- **背景环境**: 海洋
- **目标类别**: 共有十类目标，具体如下：
  - 船舶:
    - 渡船 (Ferry): 类别ID为1
    - 轮船/大船 (Vessel/Ship): 类别ID为3
    - 快艇 (Speed Boat): 类别ID为4
    - 小船 (Boat): 类别ID为5
    - 皮划艇 (Kayak): 类别ID为6
    - 帆船 (Sail boat): 类别ID为7
  - 浮标 (Buoy): 类别ID为2
  - 游泳者 (Swimming Person): 类别ID为8
  - 飞鸟/飞机 (Flying bird/plane): 类别ID为9
  - 其它 (Other): 类别ID为10

### 使用指南

#### 准备工作

1. **安装必要的库**
   确保已安装YOLO模型所需的依赖项，如PyTorch等。可以使用pip进行安装：
   ```bash
   pip install torch torchvision torchaudio
   ```

2. **下载或获取数据集**
   确保已经获得了SMD数据集，并且图像文件和对应的YOLO格式的标注文件（.txt）都准备好了。

3. **组织数据集结构**
   组织你的数据集目录结构如下：
   ```
   SMD/
   ├── images/
   │   ├── train/
   │   ├── val/
   │   └── test/
   └── labels/
       ├── train/
       ├── val/
       └── test/
   ```
   其中`images`文件夹存放图像，`labels`文件夹存放相应的标注文件。

#### 训练代码示例

下面是简单的训练YOLO模型的Python脚本示例。注意，这只是一个基础框架，实际应用中可能需要根据自己的需求进行调整。代码示例，仅供参考学习使用。

```python
import torch
from torch.utils.data import DataLoader, Dataset
from torchvision import transforms
from yolov11 import YOLOv11Model  # 假设YOLOv11模型定义在这个模块中

# 自定义Dataset类
class SMDDataset(Dataset):
    def __init__(self, image_dir, label_dir, transform=None):
        self.image_dir = image_dir
        self.label_dir = label_dir
        self.transform = transform
        # 这里需要实现加载图片和标签的逻辑
        pass
    
    def __len__(self):
        # 返回数据集大小
        pass
    
    def __getitem__(self, idx):
        # 根据索引返回一个样本的数据和标签
        pass

# 加载数据集
train_dataset = SMDDataset(image_dir='path/to/train/images', label_dir='path/to/train/labels')
train_loader = DataLoader(train_dataset, batch_size=16, shuffle=True)

# 初始化模型
model = YOLOv11Model()

# 定义损失函数和优化器
criterion = torch.nn.CrossEntropyLoss()  # 实际使用的损失函数应根据具体情况选择
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# 训练循环
for epoch in range(100):  # 假设训练100个epoch
    for i, (inputs, labels) in enumerate(train_loader):
        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, labels)
        loss.backward()
        optimizer.step()
        
        print(f'Epoch {epoch+1}/{100}, Step {i+1}, Loss: {loss.item()}')

print("训练完成")
```

