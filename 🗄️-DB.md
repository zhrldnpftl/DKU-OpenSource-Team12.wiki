## ✅ 해야 할 것

항목 | 설명
-- | --
✅ 1. sqlite3 설치 | SQLite CLI가 로컬에 있어야 함
✅ 2. schema.sql 다운로드 | GitHub에서 반드시 받아야 함
✅ 3. 명령어 실행 | 아래 명령어 입력:

## ✅ 1단계: SQLite 설치

### 🖥️ Windows 기준

### 📌 방법 1: SQLite 실행 파일 직접 설치

1. 아래 사이트로 이동
    
    👉 https://www.sqlite.org/download.html
    
2. "Precompiled Binaries for Windows"에서 다음 2개 다운로드:
    - `sqlite-tools-win32-x86-xxxx.zip` (명령줄 실행기)
3. 압축 해제 후 `sqlite3.exe` 파일을 원하는 폴더에 위치시킴
4. 커맨드라인(cmd) 열고 해당 폴더로 이동한 뒤:
    
    ```bash
    sqlite3
    ```
    
    실행되면 설치 완료!
    

## ✅ 2단계: github에서 코드 다운로드

### 📁 폴더 구조

```graphql
BYTEBITE-APP/
├── backend/
│   ├── app.py                    ← Flask 메인 서버 (진입점)
│   ├── db/
│   │   ├── fridge.db             ← SQLite DB 파일
│   │   └── schema.sql            ← 테이블 정의 SQL
│ ...
│
├── src/                      ← React Native 프론트엔드
│   ├── screens/
│		    ├── AccountSettingsScreen.js   ← 계정 설정
│		    ├── ChatbotScreen.js           ← 챗봇 레시피 추천
│		    ├── FridgeScreen.js            ← 냉장고 재료 확인/관리
│		    ├── LoginScreen.js             ← 로그인
│		    ├── SignUpScreen.js            ← 회원가입
│		    ├── SavedRecipesScreen.js      ← 저장된 레시피
│   ├── stores/
│   └── ...
├── App.js
├── package.json
└── README.md
```

## ✅ 3단계: vscode 터미널에서 명령어 실행


![image (8)](https://github.com/user-attachments/assets/5faf18d1-e48c-4e54-9305-c4ad5ed03bd8)
1. fridge.db 생성되고 테이블 구조 들어감

```powershell
cmd /c "sqlite3 fridge.db < schema.sql" 
```

1. 테이블 생성되었는지 확인

```powershell
sqlite3 fridge.db
```

```powershell
.tables
```

```powershell
fridge_items            saved_recipes
recipe_recommendations  users
```

## ✅ 1. SQLite DB 확인하는 방법

### 📌 방법 1: VSCode에서 SQLite 확장기능 사용 (추천)

1. VSCode 좌측 Extensions 아이콘 클릭 (또는 `Ctrl+Shift+X`)
2. **"[SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer)"** 또는 **"SQLite"** 검색
3. [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer) 설치
4. `backend/db/fridge.db` 파일을 클릭
5. 자동으로 테이블 구조와 데이터가 표로 나옴

### DB 구조


![image (9)](https://github.com/user-attachments/assets/f56c2cbf-e270-4126-8478-ba57fe504059)
### `schema.sql`

```sql
-- 1. 사용자 테이블
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,              -- 고유 사용자 번호 (내부 PK, 자동 증가)
    user_id TEXT NOT NULL UNIQUE,                      -- 사용자가 직접 입력한 ID (로그인용, 유니크)
    username TEXT,                                     -- 사용자 이름 또는 닉네임
    password TEXT NOT NULL,                            -- 암호화된 비밀번호
    email TEXT NOT NULL UNIQUE,                        -- 사용자 이메일 (유니크)
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,     -- 가입 일시 (기본값: 현재 시간)
    preferred_style TEXT                               -- 선호 요리 스타일 (예: 건강식, 다이어트 등)
);

-- 2. 냉장고 재료 테이블
CREATE TABLE fridge_items (
    fridge_id INTEGER PRIMARY KEY AUTOINCREMENT,       -- 고유 냉장고 항목 번호 (PK)
    user_id INTEGER NOT NULL,                          -- 소유 사용자 ID (users.id 참조)
    item_name TEXT NOT NULL,                           -- 재료 이름 (예: 양파, 간장)
    item_category TEXT,                                -- 재료 분류 (예: 채소, 육류 등)
    is_seasoning BOOLEAN DEFAULT 0,                    -- 조미료 여부 (0: 일반 재료, 1: 조미료)
    FOREIGN KEY (user_id) REFERENCES users(id)         -- users 테이블의 id와 외래키 연결
);

-- 3. 즐겨찾기 레시피 테이블
CREATE TABLE saved_recipes (
    recipe_id INTEGER PRIMARY KEY AUTOINCREMENT,       -- 즐겨찾기 고유 번호 (PK)
    user_id INTEGER NOT NULL,                          -- 저장한 사용자 ID (users.id 참조)
    RCP_SNO INTEGER NOT NULL,                          -- 레시피 고유번호 (recipes_dataset.RCP_SNO 참조)
    recipe_url TEXT,                                   -- 레시피 링크 (출처 URL)
    saved_at DATETIME DEFAULT CURRENT_TIMESTAMP,       -- 저장 일시 (기본값: 현재 시간)
    FOREIGN KEY (user_id) REFERENCES users(id),        -- 사용자 테이블과 외래키 연결
    FOREIGN KEY (RCP_SNO) REFERENCES recipes_dataset(RCP_SNO) -- 레시피 테이블과 외래키 연결
);

-- 4. 추천 레시피 기록 테이블
CREATE TABLE recipe_recommendations (
    recommendation_id INTEGER PRIMARY KEY AUTOINCREMENT,  -- 추천 기록 고유 번호 (PK)
    user_id INTEGER NOT NULL,                             -- 추천 사용자 ID (users.id 참조)
    RCP_SNO INTEGER NOT NULL,                             -- 추천된 레시피 ID (recipes_dataset.RCP_SNO 참조)
    recommended_query TEXT,                               -- 사용자 요청 문장 (예: "10분 요리 알려줘")
    recommended_url TEXT,                                 -- 추천된 레시피 링크
    recommended_at DATETIME DEFAULT CURRENT_TIMESTAMP,    -- 추천 일시 (기본값: 현재 시간)
    FOREIGN KEY (user_id) REFERENCES users(id),           -- 사용자 테이블과 외래키 연결
    FOREIGN KEY (RCP_SNO) REFERENCES recipes_dataset(RCP_SNO) -- 레시피 테이블과 외래키 연결
);

-- 5. 외부 레시피 데이터셋 테이블 (만개의 레시피)
CREATE TABLE recipes_dataset (
    RCP_SNO INTEGER PRIMARY KEY,         -- 레시피 일련번호 (고유 ID)
    RCP_TTL TEXT,                        -- 레시피 제목
    CKG_NM TEXT,                         -- 요리명
    RGTR_ID TEXT,                        -- 등록자 ID
    RGTR_NM TEXT,                        -- 등록자명
    INQ_CNT INTEGER,                     -- 조회수
    RCMM_CNT INTEGER,                    -- 추천수
    SRAP_CNT INTEGER,                    -- 스크랩수
    CKG_MTH_ACTO_NM TEXT,                -- 요리 방법 (예: 볶기, 끓이기 등)
    CKG_STA_ACTO_NM TEXT,                -- 요리 상황 (예: 손님접대, 아침식사 등)
    CKG_MTRL_ACTO_NM TEXT,               -- 요리 재료 분류 (예: 돼지고기, 채소 등)
    CKG_KND_ACTO_NM TEXT,                -- 요리 종류 (예: 찌개, 볶음 등)
    CKG_IPDC TEXT,                       -- 요리 소개
    CKG_MTRL_CN TEXT,                    -- 요리 재료 내용 (예: 양파 1개, 간장 1큰술 등)
    CKG_INBUN_NM TEXT,                   -- 인분 정보 (예: 2인분, 4인분 등)
    CKG_DODF_NM TEXT,                    -- 난이도 (예: 초보, 중급)
    CKG_TIME_NM TEXT,                    -- 요리 시간 (예: 10분, 30분 이상)
    FIRST_REG_DT TEXT                    -- 최초 등록 일시
);

```




















































































































































































































































































































