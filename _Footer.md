`<appSettings>
    <add key="MainDictFile" value="Resources\dict.txt" />
    <add key="ProbTransFile" value="Resources\prob_trans.json" />
    <add key="ProbEmitFile" value="Resources\prob_emit.json" />

    <add key="PosProbStartFile" value="Resources\pos_prob_start.json" />
    <add key="PosProbTransFile" value="Resources\pos_prob_trans.json" />
    <add key="PosProbEmitFile" value="Resources\pos_prob_emit.json" />
    <add key="CharStateTabFile" value="Resources\char_state_tab.json" />

    <add key="StopWordsFile" value="Resources\stopwords.txt" />
    <add key="IdfFile" value="Resources\idf.txt" />
</appSettings>`

wiki里这里的appsetting有错，没有改过来和现有项目同步
现在的方式应该是readme.md里显示的那样
`  <appSettings>
    <add key="JiebaConfigFileDir" value="C:\Users\weijian.li\AppData\Roaming\Excel催化剂\jieba" />
  </appSettings>`