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


# Unity UIManager 脚本文档

## 概述
`UIManager` 是一个用于管理 Unity 中 UI 面板的单例类，支持动态加载、显示、隐藏和销毁面板，并提供了层级管理和事件绑定功能。

---

## 功能

### 1. 面板管理
- **显示面板**：
  - 同步和异步加载支持。
  - 自动挂载到指定的 UI 层级。
  - 支持回调函数，便于在加载完成后执行逻辑。
- **隐藏面板**：
  - 支持隐藏或销毁面板。
  - 保持面板状态，便于重复使用。
- **获取面板实例**：
  - 通过泛型方法 `GetPanel<T>()` 获取指定类型的面板实例。

### 2. 层级管理
- 提供 4 个 UI 层级：
  - **Bottom**：底层 UI。
  - **Middle**：中间层 UI。
  - **Top**：顶层 UI。
  - **System**：系统级 UI。
- 层级之间相互独立，便于 UI 的分层管理。

### 3. 自定义事件
- 支持为 UI 控件添加自定义事件监听器，通过 `AddCustomEventListener` 方法动态绑定事件。

---

## 核心方法

### `ShowPanel<T>(UILayerType layerType = UILayerType.Middle, UnityAction<T> callBack = null, bool isSync = true)`
**描述**：显示指定类型的 UI 面板。
- **参数**：
  - `T`：继承自 `BasePanel` 的面板类型。
  - `layerType`：目标面板所属的 UI 层级，默认为 `Middle`。
  - `callBack`：加载完成后的回调函数。
  - `isSync`：是否同步加载，默认为 `true`。
- **逻辑**：
  1. 若面板已加载，则直接显示。
  2. 若面板未加载，则根据 `isSync` 参数同步或异步加载。

### `HidePanel<T>(bool isDestory = false)`
**描述**：隐藏指定类型的 UI 面板。
- **参数**：
  - `T`：继承自 `BasePanel` 的面板类型。
  - `isDestory`：是否销毁面板，默认为 `false`。
- **逻辑**：
  1. 若 `isDestory` 为 `true`，则销毁面板实例并从管理字典中移除。
  2. 否则，仅隐藏面板。

### `GetPanel<T>(UnityAction<T> callBack)`
**描述**：获取已加载的面板实例。
- **参数**：
  - `T`：继承自 `BasePanel` 的面板类型。
  - `callBack`：获取成功后的回调函数。
- **逻辑**：
  - 若面板已加载且未隐藏，则直接调用回调函数。
  - 否则，将回调函数添加到队列中，待面板加载后执行。

### `AddCustomEventListener(UIBehaviour control, EventTriggerType type, UnityAction<BaseEventData> callBack)`
**描述**：为指定的 UI 控件动态绑定事件。
- **参数**：
  - `control`：目标 UI 控件。
  - `type`：事件类型（如 `PointerClick`, `Drag` 等）。
  - `callBack`：事件触发后的回调函数。
- **逻辑**：
  1. 检查控件是否已有 `EventTrigger` 组件，若无则添加。
  2. 为事件类型创建新的 `EventTrigger.Entry`，并绑定回调函数。
  3. 将事件添加到控件的触发器列表中。

---

## 数据成员

### 核心组件
- `uiCamera`：UI 专用摄像机。
- `uiCanvas`：根画布，管理所有 UI 层级。
- `uiEventSystem`：事件系统，处理 UI 的交互。

### UI 层级
- `bottomLayer`：底层 UI 的父节点。
- `middleLayer`：中间层 UI 的父节点。
- `topLayer`：顶层 UI 的父节点。
- `systemLayer`：系统级 UI 的父节点。

### 面板管理
- `panelDic`：字典存储所有加载的面板。
  - 键：面板类型名称。
  - 值：`PanelInfo` 类，记录面板实例、回调函数和状态。

---

## 使用示例

### 显示面板
```csharp
UIManager.Instance.ShowPanel<MainMenuPanel>(UILayerType.Top, (panel) =>
{
    panel.Initialize();
});
```

### 隐藏面板
```csharp
UIManager.Instance.HidePanel<MainMenuPanel>();
```

### 添加自定义事件
```csharp
Button startButton = UIManager.Instance.GetPanel<MainMenuPanel>().GetControl<Button>("StartButton");
UIManager.AddCustomEventListener(startButton, EventTriggerType.PointerClick, (eventData) =>
{
    Debug.Log("Start button clicked!");
});
```

---

## 注意事项
1. **资源路径**：所有 UI 资源需存放在 `Resources/Prefabs/UI` 文件夹中，文件名与面板类名一致。
2. **层级结构**：`Canvas` 下需包含 `Bottom`, `Middle`, `Top`, `System` 四个子节点。
3. **事件系统**：需确保 `EventSystem` 存在于场景中，或由 `UIManager` 自动加载。

---

## 待扩展功能
1. 支持动态调整层级顺序。
2. 添加面板状态管理（如最小化、全屏化）。
3. 优化异步加载的性能与错误处理。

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

