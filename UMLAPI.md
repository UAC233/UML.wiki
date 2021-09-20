# 获取更新日志
更新日志是txt格式，你可以使用很简单的代码获取到更新日志。
API网址：https://uac233.github.io/UML/umlapi/get/content/changelogs.txt

#### 获取日志的方法 - C# WPF
首先创建一个Textbox（可以储存String数据格式的控件都可以）
然后把刚刚创建的Textbox取名一下。
接着创建一个方法名GetChangeLogs()（取名随意）
如果Textbox的名字是tb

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