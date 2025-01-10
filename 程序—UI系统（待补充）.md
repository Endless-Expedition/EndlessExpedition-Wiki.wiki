# BasePanel

## 概述
`BasePanel` 是一个抽象类，用于处理 UI 面板的逻辑。它通过字典管理子控件，为 UI 操作提供了基础功能，同时定义了两个抽象方法供具体实现类扩展。

---

## 功能

### 1. 子控件管理
- 使用 `Dictionary<string, UIBehaviour>` 存储子控件。
- 自动扫描面板中的子控件，并根据控件类型和重要性优先级添加到字典中。
- 支持动态获取控件功能，避免硬编码控件引用。

### 2. 控件查找与分类
- 默认跳过一些常见的默认子控件（如 `Image`, `Text (TMP)` 等），避免不必要的干扰。
- 提供 `FindChildrenControl<T>` 方法，自动递归查找所有子对象中指定类型的控件。

### 3. 扩展与实现
- 通过 `ShowMe()` 和 `HideMe()` 抽象方法，子类可以自定义面板的显示与隐藏逻辑。

---

## 核心方法

### `Awake()`
在脚本启动时：
- 自动调用 `FindChildrenControl<T>`，依次查找 `Button`, `Toggle`, `Slider`, `InputField` 等常用 UI 控件。
- 子控件被添加到 `controlDic` 字典中，避免重复添加或无效组件。

### `GetControl<T>(string name)`
根据控件名称和类型从字典中检索子控件：
- **参数**：
  - `name`：控件的名称。
  - `T`：目标控件的类型。
- **返回**：
  - 匹配控件（若找到）。
  - 错误日志（若未找到或类型不匹配）。

### `FindChildrenControl<T>()`
查找面板中所有指定类型的控件，并存储到字典：
- **逻辑**：
  - 跳过默认控件名称。
  - 按控件重要性优先级查找（如按钮、滑块优先于文本控件）。

---

## 抽象方法

### `ShowMe()`
- 显示面板的逻辑。
- 具体实现留给子类。

### `HideMe()`
- 隐藏面板的逻辑。
- 具体实现留给子类。

---

## 数据成员

### `Dictionary<string, UIBehaviour> controlDic`
- 储存子控件的字典，键为控件名称，值为控件组件。
- 确保子控件名称唯一且具有实际意义。

### `List<string> defaultNameList`
- 包含默认控件名称列表，用于忽略非自定义控件。

---

## 代码示例

### 子类实现
```csharp
public class ExamplePanel : BasePanel
{
    public override void ShowMe()
    {
        gameObject.SetActive(true);
        Debug.Log("Panel Shown");
    }

    public override void HideMe()
    {
        gameObject.SetActive(false);
        Debug.Log("Panel Hidden");
    }
}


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

