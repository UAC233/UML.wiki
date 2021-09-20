# 获取更新日志
更新日志是txt格式，你可以使用很简单的代码获取到更新日志。
API网址：https://uac233.github.io/UML/umlapi/get/content/changelogs.txt

#### 获取日志的方法 - C# WPF
* 需要创建textblock并且改名，下面的代码块的textblock的名字为"tb"。
```csharp

        private async void GetChangeLogs()
        {
            await Task.Run(async () =>
            {
                try
                {
                    HttpResponseMessage response = await client.GetAsync("https://uac233.github.io/UML/umlapi/get/content/changelogs.txt");
                    response.EnsureSuccessStatusCode();
                    StreamReader sr = new StreamReader(await response.Content.ReadAsStreamAsync(), Encoding.UTF8);
                    Dispatcher.Invoke(() =>
                    {
                        while (sr.Peek() >= 0)
                        {
                            tb.Text += sr.ReadLine() + "\n";
                        }
                    });
                    sr.Close();
                }
                catch
                {
                    
                }
            });
        }

```
目前，这只是一个方法。我们需要调用他。
```csharp
    public partial class ChangeLogs : System.Windows.Controls.Page
    {
        public ChangeLogs()
        {
            InitializeComponent();
            GetChangeLogs();
        }
```
