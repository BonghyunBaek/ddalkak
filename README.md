# 딸깍딸깍 (무료 버전)

변리사 수습 지원용 이력서·자기소개서를 특허법인별로 맞춰 써 주는 웹사이트예요.

- 서버도, API 키도, 결제도 필요 없는 정적 사이트예요. 파일은 `index.html` 하나뿐이에요.
- AI가 필요한 단계에서는 요청문을 보여 줘요. 사용자가 각자 쓰는 Claude나 ChatGPT(무료 계정 가능)에 붙여넣고, 받은 답변을 다시 붙여넣으면 결과가 페이지에 들어가요.
- 입력한 내용, 자료 보관함, 사진, 서명은 사용자 브라우저(localStorage)에만 저장돼요. 사이트 운영자는 볼 수 없어요.

## 배포 (GitHub → Vercel)

1. GitHub에 새 저장소를 만들고 `index.html`(과 이 README)을 올려요.
2. Vercel에서 Add New → Project → 저장소 Import를 누르고, Framework Preset은 **Other** 그대로 두고 Deploy를 눌러요.
3. `프로젝트이름.vercel.app` 주소가 생겨요. 환경변수는 필요 없어요.

파일을 고쳐서 GitHub에 다시 올리면 Vercel이 자동으로 다시 배포해요.
