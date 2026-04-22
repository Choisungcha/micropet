# MicroPet

습관 형성을 돕는 1인용 게임화 앱. AI를 활용해 큰 목표를 작은 습관으로 쪼개고, 이를 실천하며 펫을 성장시키세요.

## 기능

- AI 기반 마이크로 습관 생성 (Qwen API via DashScope)
- 펫 성장 시스템 (포만감, 경험치)
- 코인 시스템 및 슬롯 관리
- 로컬 스토리지 기반 상태 저장

## 설치 및 실행

1. 의존성 설치:
   ```bash
   npm install
   ```

2. 환경변수 설정 (.env.local):
   ```
   NEXT_PUBLIC_QWEN_API_KEY=your_dashscope_api_key_here
   ```

3. 개발 서버 실행:
   ```bash
   npm run dev
   ```

## 기술 스택

- Next.js 14 (App Router)
- React 18
- TypeScript
- Tailwind CSS
- Lucide React (아이콘)# micropet
