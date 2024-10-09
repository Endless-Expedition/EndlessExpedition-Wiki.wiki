# 卡牌/角色UI 共同的基类 EntityUIBase

EntityUI功能
* 鼠标放上后会高亮并且显示起详细信息
* 鼠标可以拖动卡牌
  * 拖动过程中松手的时候如果没有可以交互的UI
    * 如果卡牌目标可以是空 则直接触发卡牌效果
    * 如果卡牌的目标不可以为空 则回到原来的位置
  * 拖动过程中松手的时候如果有可以交互的UI
    * 如果有多个可交互的UI 则根据


> 继承MonoBehavior的非UI类如果要继承添加IXXXHandler组件条件
> * 场景内必须具有EventSystem对象
> * 确保主相机 Physics 2D Raycaster或Physics  Raycaster
> * 该对象必须有Collider组件

