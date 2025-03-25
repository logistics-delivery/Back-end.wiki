<html>
<body>
<!--StartFragment--><p>아래는 5가지 방법 중 팀 프로젝트에서 사용하기 좋은 방법인 2가지 방법을 적어놓았습니다!</p>
<p>공유 드린 방법은 Docker에 적합한 “<strong>방법2. application.yml 을 외부 파일로 관리하기”</strong> 입니다</p>
<hr>
<h2><strong>방법 1. 환경 변수 (Environment Variables) 사용하기</strong></h2>
<p>Spring Boot에서 <code>application.yml</code>에 직접 시크릿 값을 저장하지 않고, 환경 변수로 관리하는 방법</p>
<h3>🔹 설정 방법:</h3>
<ol>
<li>
<p><strong><code>application.yml</code>에서 환경 변수로 불러오기</strong></p>
<pre><code class="language-yaml">
secret:
  key: ${SECRET_KEY}
</code></pre>
</li>
<li>
<p><strong>로컬 개발 환경에서 환경 변수 설정</strong></p>
<ul>
<li>
<p><strong>Mac/Linux (bash/zsh)</strong></p>
<pre><code>export SECRET_KEY=&quot;my-secret-key&quot;
</code></pre>
</li>
<li>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code>$env:SECRET_KEY=&quot;my-secret-key&quot;
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>배포 환경에서는 환경 변수 설정</strong></p>
<ul>
<li>AWS, Docker, Kubernetes 등의 환경에서는 환경 변수를 설정해서 보안성을 유지 가능.</li>
</ul>
</li>
</ol>
<hr>
<h2>방법2. <strong><code>application.yml</code>을 외부 파일로 관리하기</strong></h2>
<p>Spring Boot에서는 <code>application.yml</code> 파일을 프로젝트 내부가 아닌 <strong>외부 파일</strong>로 관리할 수도 있음</p>
<h3>🔹 설정 방법:</h3>
<ol>
<li>
<p><code>application.yml</code>에서 파일을 참조하도록 설정</p>
<pre><code class="language-yaml">secret:
  key: ${SECRET_KEY_FILE:/path/to/secret.key}
</code></pre>
</li>
<li>
<p><code>/path/to/secret.key</code> 파일에 시크릿 값을 저장하고 <code>.gitignore</code>에 추가</p>
</li>
</ol>
<p>이 방법은 특히 <strong>Docker 환경</strong>이나 <strong>서버에 직접 배포할 때</strong> 유용.</p>
<hr>
<h2>✨ 민감 정보를 어떻게 관리 할 것인가?</h2>

방법 | 장점 | 단점
-- | -- | --
.gitignore | 간단하고 빠름 | 협업 시 공유 불편
환경 변수 | 보안 강화, 여러 환경에서 적용 가능 | 로컬 개발 시 관리 필요
외부 파일 | 보안 강화, Docker에 적합 | 경로 관리 필요
Spring Cloud Config | 중앙 관리 가능, 확장성 좋음 | 추가 서버 필요
AWS Secrets Manager / Vault | 강력한 보안, 권한 관리 가능 | 비용 발생 가능


<hr>
<h2>💡 어떤 상황에 사용하면 좋을 것인가?</h2>
<ul>
<li><strong>개인 프로젝트</strong>: <code>.gitignore</code> + 환경 변수</li>
<li><strong>팀 프로젝트</strong>: 환경 변수 + 외부 파일</li>
<li><strong>기업 환경</strong>: AWS Secrets Manager 또는 Vault 사용</li>
</ul>
<!-- notionvc: 3dafa4a2-a342-4b03-994a-4f9d7fab7cdc --><!--EndFragment-->
</body>
</html>