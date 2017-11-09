<h1 id="toc_0">입력값을 입력해주는 FileReader</h1>

<p><img src="https://github.com/jhoon07/-java-FileReader/blob/master/problem.png" width="50%" height="50%" alt="probelm"></p>

<p>위와 같은 상황에서 입력값을 자동으로 입력해준다.</p>

<p>FileReader.java를 패키지에 추가한다.</p>

<div><pre><code class="language-none">FileRead file = new FileRead(&quot;읽어올 파일 경로&quot;);
ArrayList lists = file.read();
        
Iterator it = lists.iterator();
        
it.next()...</code></pre></div>

<p>이후 차례대로 <strong>it.next()</strong> 가지고 하나씩 숫자를 불러올 수 있다.</p>

<p>위 그림의 경우 첫번째 줄에는 삼각형의 크기가 주어진다.</p>

<p>convert() 함수는 위의 it.next()는 object로 값이 나온다.
이를 Integer로 바꾸기 위한 함수</p>

<div><pre><code class="language-none">static int convert(Object obj){
    return Integer.parseInt(obj.toString());
}
...
...
...

int input = convert(it.next());</code></pre></div>

<p>다음 반복적으로 자신이 원하는 배열의 위치에 값을 넣어주면 된다.</p>

<div><pre><code class="language-none">for (int i = 1; i &lt; input + 1; i++) {
        for (int j = 1; j &lt; i + 1; j++) {
            num[i][j] = convert(it.next());
        }
}
</code></pre></div>
