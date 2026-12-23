VERAMOS / Cloudflare Pages
1. Cloudflare에서 R2 버킷 생성 (결제수단 등록이 필요할 수 있음).
2. GitHub 비공개 저장소에 이 폴더의 내용 전체 업로드.
3. Cloudflare Workers & Pages > Pages > Git 연결. Framework none, build command 비움, output directory public.
4. Pages 프로젝트 Settings > Bindings에서 R2 bucket binding 이름 GALLERY로 연결.
5. Settings > Variables and Secrets에서 ADMIN_PASSWORD를 Secret으로 설정 (길고 고유한 비밀번호). Production 환경에 적용.
6. 재배포 후 사이트 ADMIN에서 등록. 업로드 파일은 공개되며 원본 그대로 R2에 저장됨. 최대 20MB/장. 요금 및 무료 한도는 Cloudflare에서 확인.
로컬 미리보기: public/index.html 열기. 서버 업로드는 배포 및 설정 후에만 동작. 단순 드래그앤드롭 배포는 Functions를 지원하지 않으므로 Git 연결 또는 Wrangler 사용.

관리: 우측 상단 + 버튼으로 업로드, 관리자 비밀번호 입력 후 이미지 위 삭제 버튼으로 삭제. 로컬 미리보기의 이미지는 해당 브라우저에만 저장되며 공개 사이트로 자동 이전되지 않습니다.
