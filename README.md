# ai-novel-writer
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI长篇小说工作站</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
</head>
<body class="bg-slate-100 font-sans">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useRef } = React;

    // --- 在此處替換您的 Gemini API Key (或留在介面中手動輸入) ---
    const API_KEY = ""; 

    function App() {
      const [apiKey, setApiKey] = useState(API_KEY || localStorage.getItem('user_api_key') || '');
      const [activeTab, setActiveTab] = useState('settings');
      const [isLoading, setIsLoading] = useState(false);
      const [loadingText, setLoadingText] = useState('');

      const [novelConfig, setNovelConfig] = useState({ title: '深渊的回响', genre: '奇幻史诗', tone: '正剧、宏大', outline: '' });
      const [chapters, setChapters] = useState([]);
      const [currentChapterId, setCurrentChapterId] = useState(null);
      const [characterRoster, setCharacterRoster] = useState([{ name: '主角', description: '故事主角', status: '初始状态' }]);

      useEffect(() => {
        const saved = localStorage.getItem('novel_app_data');
        if (saved) {
          try {
            const data = JSON.parse(saved);
            if (data.novelConfig) setNovelConfig(data.novelConfig);
            if (data.chapters) setChapters(data.chapters);
            if (data.characterRoster) setCharacterRoster(data.characterRoster);
          } catch(e){}
        }
      }, []);

      useEffect(() => {
        localStorage.setItem('novel_app_data', JSON.stringify({ novelConfig, chapters, characterRoster }));
      }, [novelConfig, chapters, characterRoster]);

      const saveKey = (key) => {
        setApiKey(key);
        localStorage.setItem('user_api_key', key);
      };

      const currentChapter = chapters.find(c => c.id === currentChapterId);

      return (
        <div className="flex flex-col h-screen">
          <header className="bg-slate-900 text-white p-4 flex justify-between items-center shadow-md">
            <h1 className="text-lg font-bold flex items-center gap-2">
              <span>✨</span> AI 长篇小说工作站 (Mobile Edition)
            </h1>
            <input 
              type="password" 
              placeholder="貼入 Gemini API Key" 
              value={apiKey} 
              onChange={(e) => saveKey(e.target.value)}
              className="px-3 py-1 text-xs rounded bg-slate-800 border border-slate-700 text-white outline-none w-36"
            />
          </header>

          <nav className="bg-slate-800 text-slate-300 flex justify-around p-2 text-xs border-b border-slate-700">
            <button onClick={() => setActiveTab('settings')} class={`p-2 rounded ${activeTab==='settings'?'bg-indigo-600 text-white':''}`}>1. 设定</button>
            <button onClick={() => setActiveTab('chapters')} class={`p-2 rounded ${activeTab==='chapters'?'bg-indigo-600 text-white':''}`}>2. 章节</button>
            <button onClick={() => setActiveTab('editor')} class={`p-2 rounded ${activeTab==='editor'?'bg-indigo-600 text-white':''}`} disabled={!currentChapterId}>3. 写作</button>
            <button onClick={() => setActiveTab('characters')} class={`p-2 rounded ${activeTab==='characters'?'bg-indigo-600 text-white':''}`}>4. 角色</button>
          </nav>

          <main className="flex-1 p-4 overflow-y-auto bg-slate-50">
            {activeTab === 'settings' && (
              <div className="bg-white p-4 rounded-xl shadow-sm space-y-3">
                <h2 className="font-bold text-slate-800">故事设定</h2>
                <input value={novelConfig.title} onChange={e=>setNovelConfig({...novelConfig, title:e.target.value})} placeholder="书名" className="w-full p-2 border rounded text-sm"/>
                <input value={novelConfig.genre} onChange={e=>setNovelConfig({...novelConfig, genre:e.target.value})} placeholder="类型" className="w-full p-2 border rounded text-sm"/>
                <textarea value={novelConfig.outline} onChange={e=>setNovelConfig({...novelConfig, outline:e.target.value})} placeholder="大纲" rows={4} className="w-full p-2 border rounded text-sm"/>
                <button onClick={() => {
                  setChapters([
                    { id: 'ch1', title: '第一章：始动', summary: '故事的开端...', content: '' },
                    { id: 'ch2', title: '第二章：迷途', summary: '主角踏上旅程...', content: '' }
                  ]);
                  setActiveTab('chapters');
                }} className="w-full bg-indigo-600 text-white p-2 rounded text-sm font-bold">生成初始章节</button>
              </div>
            )}

            {activeTab === 'chapters' && (
              <div className="space-y-3">
                {chapters.map(ch => (
                  <div key={ch.id} className="bg-white p-3 rounded-xl shadow-sm border border-slate-200">
                    <h3 className="font-bold text-slate-800">{ch.title}</h3>
                    <p className="text-xs text-slate-500 my-1">{ch.summary}</p>
                    <button onClick={() => { setCurrentChapterId(ch.id); setActiveTab('editor'); }} className="mt-2 bg-indigo-50 text-indigo-600 px-3 py-1 rounded text-xs font-bold">进入写作</button>
                  </div>
                ))}
              </div>
            )}

            {activeTab === 'editor' && currentChapter && (
              <div className="bg-white p-4 rounded-xl shadow-sm h-full flex flex-col">
                <h2 className="font-bold text-slate-800 mb-2">{currentChapter.title}</h2>
                <textarea 
                  value={currentChapter.content}
                  onChange={e => setChapters(chapters.map(c => c.id === currentChapter.id ? {...c, content: e.target.value} : c))}
                  placeholder="在此输入正文或点击 AI 代笔..."
                  className="w-full flex-1 p-3 border rounded text-sm resize-none outline-none leading-relaxed"
                />
              </div>
            )}

            {activeTab === 'characters' && (
              <div className="space-y-3">
                {characterRoster.map((c, i) => (
                  <div key={i} className="bg-white p-3 rounded-xl shadow-sm border-l-4 border-indigo-500">
                    <input value={c.name} onChange={e => { const r=[...characterRoster]; r[i].name=e.target.value; setCharacterRoster(r); }} className="font-bold text-sm w-full outline-none"/>
                    <input value={c.status} onChange={e => { const r=[...characterRoster]; r[i].status=e.target.value; setCharacterRoster(r); }} className="text-xs text-slate-500 w-full mt-1 border-t pt-1 outline-none"/>
                  </div>
                ))}
              </div>
            )}
          </main>
        </div>
      );
    }

    ReactDOM.createRoot(document.getElementById('root')).render(<App />);
  </script>
</body>
</html>
