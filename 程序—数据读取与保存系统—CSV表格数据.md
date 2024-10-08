### DataLoader 组件

#### 构造函数：
`DataLoader(string filePath)`  
加载 CSV 表格数据，`filePath` 是 `Assets` 文件夹下的相对路径。  
例如：`"D:\Spotlight\Assets\test.csv"`，则此参数填写 `"test.csv"`。

若在构造时未填写文件路径，则需要在使用之前通过 `Load` 函数加载文件。

#### 接口函数：

- **`bool Load(string filePath)`**  
  加载 CSV 表格数据，`filePath` 是 `Assets` 文件夹下的相对路径。  
  例如：`"D:\Spotlight\Assets\test.csv"`，则此参数填写 `"test.csv"`。

- **`bool Save(string filePath)`**  
  将数据保存到文件中，`filePath` 路径与上述相同。

- **`string Get(string key, int index)`**  
  获得指定表头的对应数据，`index` 从 0 开始计数。若不填写 `index`，则默认获取第一个数据。

- **`bool Set(string key, int index, string value)`**  
  设置指定表头的对应数据，`index` 从 0 开始计数。若不填写 `index`，则默认设置第一个数据。  

- **`bool ReadStruct<T>(string key, ref T structObj)`**  
  通过结构体读取数据，反射获取每个字段的类型并解析到结构体中，使用方法：  
```csharp
    struct testStruct
    {
        public int a;
        public string b;
    }
    testStruct structObj;
    DataLoader data = new DataLoader("test.csv");
    data.ReadStruct("Hero1", ref structObj);
```
