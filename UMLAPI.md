# 获取更新日志
### 更新日志是txt格式，你可以使用很简单的代码获取到更新日志。
### API网址：https://uac233.github.io/UML/umlapi/get/content/changelogs.txt

#### C# WPF
首先创建一个Textbox（可以储存String数据格式的控件都可以）
然后把你刚刚创建的Textbox取名一下。
接着创建一个方法名_GetChangeLogs()_ （取名随意）
如果Textbox的名字是_tb_
`            await Task.Run(async () =>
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
                            UMLChangeLogsTextbox.Text += sr.ReadLine() + "\n";
                        }
                    });
                    sr.Close();
                }
                catch 
                {
                    
                }
            });
        }`