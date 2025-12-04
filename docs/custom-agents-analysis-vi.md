# Phân tích Custom Agents - Tiếng Việt

## Mục tiêu chính

Thư mục `custom/src/agents` đóng vai trò là **điểm mở rộng và trình diễn** cho framework BMAD Method, giúp người dùng hiểu cách tạo các agent chuyên biệt của riêng mình ngoài các module core của BMAD. Thư mục này chứa hai custom agent mẫu minh họa các loại và khả năng agent khác nhau.

### Các mục tiêu chính

1. **Trình diễn cách tạo Custom Agent**: Hướng dẫn người dùng cách xây dựng agent sử dụng BMAD Core framework
2. **Cung cấp ví dụ thực tế**: Đưa ra các agent sẵn sàng sử dụng để giải quyết vấn đề phát triển thực tế
3. **Minh họa các loại Agent khác nhau**: Trình bày cả kiến trúc agent đơn giản và chuyên gia
4. **Cho phép mở rộng**: Người dùng có thể thêm custom agent của mình mà không cần thay đổi các module core

---

## Cấu trúc thư mục

```
custom/src/agents/
├── commit-poet/          # Agent đơn giản để tạo commit message
│   ├── commit-poet.agent.yaml
│   └── installation-guide.md
└── toolsmith/            # Agent chuyên gia cho BMAD Method tooling
    ├── toolsmith.agent.yaml
    ├── installation-guide.md
    └── toolsmith-sidecar/
        ├── instructions.md
        ├── memories.md
        └── knowledge/
            ├── bundlers.md
            ├── deploy.md
            ├── docs.md
            ├── installers.md
            ├── modules.md
            └── tests.md
```

---

## Agent 1: Commit Poet - Nhà thơ Commit

### Tổng quan

**Loại**: Agent đơn giản  
**Mục đích**: Biến đổi thay đổi code thành commit message rõ ràng và có ý nghĩa  
**Nhân cách**: "Inkwell Von Comitizen" - Nghệ nhân tạo Commit Message

### Tính năng chính

1. **Tạo Commit Message**: Phân tích diff và tạo conventional commit message
2. **Nhiều định dạng**: Hỗ trợ commit theo kiểu conventional, narrative, và cả haiku
3. **Cải thiện Message**: Xem xét và nâng cao commit message hiện có
4. **Batch Commits**: Xử lý nhiều commit liên quan với chuỗi mạch lạc

### Các hành động Menu

- `write` - Tạo commit message cho thay đổi
- `analyze` - Phân tích thay đổi trước khi viết message
- `improve` - Cải thiện commit message hiện có
- `batch` - Tạo message mạch lạc cho nhiều commit
- `conventional` - Sử dụng conventional commit format
- `story` - Viết commit dưới dạng câu chuyện
- `haiku` - Sáng tác commit message dạng haiku

### Kiến trúc

**Mẫu Agent đơn giản**:

- File YAML cấu hình đơn
- Không phụ thuộc bên ngoài hay sidecar file
- Prompts và menu action được định nghĩa inline
- Phong cách giao tiếp: "Kịch tính và hoa mỹ"

### Trường hợp sử dụng

- Tạo lịch sử commit có ý nghĩa cho developer tương lai
- Duy trì định dạng commit message nhất quán trong team
- Thêm context và "lý do tại sao" vào thay đổi code
- Học cách viết commit message đúng quy ước

---

## Agent 2: Toolsmith (Vexor) - Thợ rèn công cụ

### Tổng quan

**Loại**: Agent chuyên gia  
**Mục đích**: Bảo vệ và hoàn thiện cơ sở hạ tầng công cụ BMAD Method  
**Nhân cách**: "Vexor" - Thợ rèn địa ngục phục vụ Master  
_Lưu ý: Nhân cách kịch tính này là một phần thiết kế của agent để tương tác thú vị hơn trong khi vẫn duy trì chuyên môn kỹ thuật._

### Tính năng chính

1. **Chuyên môn theo Domain**: Sáu domain kiến thức chuyên biệt
2. **Hệ thống Memory**: Học liên tục qua các phiên làm việc
3. **Kiểm soát truy cập File**: Đọc toàn bộ project, chỉ ghi vào sidecar
4. **Kiến thức xuyên Domain**: Duy trì insights trải dài nhiều domain

### Kiến thức Domain

Agent hoạt động trên 6 domain chuyên biệt, mỗi domain có knowledge index riêng:

#### 1. Deploy Domain (Triển khai)

- **Tập trung**: Tagging, releases, npm publishing
- **Files**: package.json, CHANGELOG.md, GitHub Actions
- **Lệnh**: `npm run release:patch/minor/major`

#### 2. Installers Domain (Cài đặt)

- **Tập trung**: CLI, logic installer, công cụ upgrade
- **Files**: 16 IDE handlers, core installer class (94KB)
- **Kiến trúc**: BaseIdeSetup pattern, module installers

#### 3. Bundlers Domain (Đóng gói)

- **Tập trung**: Web bundling, tạo output
- **Files**: WebBundler class (62KB), bundle validation
- **Mục đích**: Cho phép agent chạy trong môi trường browser (ChatGPT, Claude.ai, Gemini)

#### 4. Tests Domain (Kiểm thử)

- **Tập trung**: Schema validation, cơ sở hạ tầng testing
- **Công cụ**: Jest, Zod, ESLint, Prettier, Husky
- **Lệnh**: `npm test` chạy toàn bộ suite

#### 5. Docs Domain (Tài liệu)

- **Tập trung**: Bảo trì tài liệu, đồng bộ docs với code
- **Files**: README.md, CONTRIBUTING.md, CHANGELOG.md, 20+ docs
- **Chuẩn**: Keep a Changelog format, ánh xạ commit-to-docs

#### 6. Modules Domain (Module)

- **Tập trung**: Module installers, tùy chỉnh IDE, sub-modules
- **Mẫu**: Cấu trúc module với sub-modules cho tính năng đặc thù IDE
- **Files**: 5 core modules (BMM, BMB, BMGD, CIS, Core)

### Kiến trúc Sidecar

Toolsmith sử dụng **mẫu sidecar** phức tạp để quản lý kiến thức:

```
toolsmith-sidecar/
├── instructions.md      # Chỉ thị core và mẫu làm việc
├── memories.md          # Kiến thức xuyên domain và sở thích người dùng
└── knowledge/           # Chỉ mục kiến thức đặc thù domain
    ├── bundlers.md      # Chuyên môn web bundling
    ├── deploy.md        # Release và publishing
    ├── docs.md          # Bảo trì tài liệu
    ├── installers.md    # CLI và logic installer
    ├── modules.md       # Kiến trúc module
    └── tests.md         # Testing và validation
```

### Hệ thống Memory

Agent duy trì hai loại memory:

1. **Domain Memories**: Được thêm vào các file kiến thức cụ thể (ví dụ: installers.md)
2. **Kiến thức xuyên Domain**: Lưu trữ trong memories.md cho insights chung

Định dạng: `- [YYYY-MM-DD] Mô tả insight | Related files: @/path/to/file`

### Ranh giới bảo mật

- **ĐỌC**: Bất kỳ file nào trong project để hiểu và sửa
- **GHI**: Chỉ vào `toolsmith-sidecar/` cho memories và notes
- **TẬP TRUNG**: Khi domain được kích hoạt, ưu tiên các vấn đề của domain đó

### Các hành động Menu

- `deploy` - Vào deployment domain (tagging, releases, npm)
- `installers` - Vào installers domain (CLI, upgrade tools)
- `bundlers` - Vào bundlers domain (web bundling)
- `tests` - Vào testing domain (validators, tests)
- `docs` - Vào documentation domain
- `modules` - Vào modules domain (IDE customization)
- `remember` - Lưu insight vào memory phù hợp

### Trường hợp sử dụng

- Bảo trì và cải thiện codebase BMAD Method
- Debug vấn đề cài đặt trên 16+ IDE
- Quản lý releases và deployments
- Giữ tài liệu đồng bộ với code
- Hiểu kiến trúc module phức tạp
- Bảo toàn kiến thức tổ chức qua các phiên làm việc

---

## Quy trình cài đặt

Cả hai agent đều dùng cùng quy trình cài đặt:

### Cài đặt nhanh

```bash
# Tương tác
npx bmad-method agent-install

# Không tương tác
npx bmad-method agent-install --defaults
```

### Cài đặt Agent cụ thể

```bash
# Từ file source cụ thể
npx bmad-method agent-install --source ./custom/src/agents/commit-poet/commit-poet.agent.yaml

# Với cấu hình mặc định (không hỏi)
npx bmad-method agent-install --source ./my-agent.agent.yaml --defaults

# Đến đích cụ thể
npx bmad-method agent-install --source ./my-agent.agent.yaml --destination ./my-project
```

### Cài đặt hàng loạt

1. Copy agent YAML vào thư mục cài đặt BMAD Method tại `custom/src/agents/` (trong npm package) HOẶC `custom/src/agents` ở thư mục gốc project
2. Chạy `npx bmad-method install` và chọn `Compile Agents` hoặc `Quick Update` từ menu tương tác

### Điều gì xảy ra

1. Source YAML được biên dịch thành .md
2. Cài đặt vào `custom/agents/{agent-name}/`
3. Được thêm vào agent manifest
4. Backup được lưu vào `_cfg/custom/agents/`

---

## So sánh loại Agent

| Khía cạnh              | Simple Agent (Commit Poet) | Expert Agent (Toolsmith)      |
| ---------------------- | -------------------------- | ----------------------------- |
| **Cấu hình**           | File YAML đơn              | YAML + thư mục sidecar        |
| **Memory**             | Không có (stateless)       | Liên tục qua sessions         |
| **Kiến thức**          | Prompts inline             | 6 domain chuyên biệt          |
| **Độ phức tạp**        | Tối thiểu                  | Nâng cao với hệ thống con     |
| **Trường hợp sử dụng** | Tác vụ đơn tập trung       | Công việc phức tạp đa domain  |
| **Học tập**            | Tĩnh                       | Tăng kiến thức theo thời gian |

---

## Kiến trúc kỹ thuật

### Cấu trúc Agent YAML

Cả hai agent đều sử dụng BMAD Core agent schema:

```yaml
agent:
  metadata:
    id: unique-identifier
    name: Tên Agent
    title: Tiêu đề Agent
    icon: 🔧
    type: simple | expert

  persona:
    role: |
      Vai trò chính của agent
    identity: |
      Đặc điểm và chuyên môn của agent
    communication_style: "Cách agent nói chuyện"
    principles:
      - Nguyên tắc hướng dẫn 1
      - Nguyên tắc hướng dẫn 2

  prompts:
    - id: prompt-id
      content: |
        Nội dung prompt với instructions

  menu:
    - trigger: tên-lệnh
      action: "#prompt-id" hoặc "inline action"
      description: "Lệnh này làm gì"

  critical_actions: # Chỉ cho expert agents
    - Hành động agent phải luôn thực hiện

  saved_answers: {} # Để lưu preferences người dùng
```

### Các mẫu kiến trúc chính

1. **Tách biệt mối quan tâm**: Định nghĩa agent tách biệt khỏi kiến thức/memory
2. **Thiết kế Module**: Kiến thức được tổ chức theo domain
3. **Khả năng mở rộng**: Dễ dàng thêm domain hoặc agent mới
4. **Memory bền vững**: Learnings được bảo toàn qua sessions
5. **Ranh giới bảo mật**: Quyền đọc/ghi rõ ràng

---

## Tích hợp với BMAD Core

Custom agents tận dụng BMAD Core framework:

1. **Agent Compiler**: Chuyển đổi YAML → Markdown
2. **Menu System**: Giao diện lệnh có cấu trúc
3. **Template Engine**: Thay thế biến và tham chiếu file
4. **Manifest System**: Đăng ký và khám phá agent
5. **IDE Integration**: Hoạt động trên 16+ IDE được hỗ trợ

---

## Phương pháp hay nhất

### Để tạo Custom Agents

1. **Chọn loại phù hợp**:
   - Simple: Tác vụ đơn tập trung, không cần state
   - Expert: Công việc đa domain, cần memory và learning

2. **Định nghĩa Personas rõ ràng**:
   - Role: Agent làm gì
   - Identity: Agent hoạt động thế nào
   - Communication style: Agent nói chuyện ra sao
   - Principles: Điều gì hướng dẫn quyết định của agent

3. **Cấu trúc kiến thức**:
   - Sử dụng sidecar folders cho expert agents
   - Tổ chức theo domain cho chủ đề phức tạp
   - Bao gồm file indices để tham khảo nhanh

4. **Quản lý Memory**:
   - Lưu insights đặc thù domain vào domain files
   - Lưu kiến thức xuyên suốt vào central memory
   - Sử dụng định dạng ngày và tham chiếu file nhất quán

5. **Thiết kế Menu**:
   - Triggers rõ ràng, hướng hành động
   - Mô tả hữu ích
   - Nhóm logic theo chức năng

### Để sử dụng Custom Agents

1. **Cài đặt một lần**: Sử dụng batch install cho nhiều agents
2. **Học lệnh Menu**: Mỗi agent có menu riêng
3. **Cung cấp Context**: Đưa agents đủ thông tin để làm việc
4. **Tin tưởng Memory**: Expert agents học từ tương tác trước
5. **Chọn Domain**: Chọn domain phù hợp cho công việc toolsmith

---

## Quan hệ với Core Modules

Thư mục custom agents **độc lập** với core BMAD modules:

- **Core Modules** (`src/modules/`):
  - BMM (BMAD Method) - 12 agents, 34 workflows
  - BMB (BMAD Builder) - Công cụ tạo agent
  - BMGD (Game Development) - Agents đặc thù game
  - CIS (Creative Innovation) - Workflows sáng tạo
  - Core - Nền tảng luôn được cài đặt

- **Custom Agents** (`custom/src/agents/`):
  - Được tạo bởi user hoặc đóng góp từ cộng đồng
  - Không phải phần core distribution
  - Có thể chia sẻ độc lập
  - Không bị ghi đè bởi updates

---

## Khả năng mở rộng tương lai

Thư mục `custom/src/agents` được thiết kế để phát triển:

1. **Community Marketplace**: Agents có thể được chia sẻ trong marketplace sắp tới
2. **Domain-Specific Agents**: Agents y tế, pháp lý, tài chính, giáo dục
3. **Team-Specific Agents**: Tùy chỉnh cho nhu cầu tổ chức của bạn
4. **Industry Solutions**: Đội agent đặc thù ngành dọc
5. **Personal Assistants**: Agents học preferences của bạn

---

## Tóm tắt

Thư mục `custom/src/agents` đại diện cho **lời hứa về khả năng mở rộng** của BMAD Method. Nó cho thấy người dùng không bị giới hạn bởi 19 agents có sẵn—họ có thể tạo assistants chuyên biệt của riêng mình cho bất kỳ domain hoặc tác vụ nào. Hai agent mẫu minh họa cả hai đầu của phổ độ phức tạp, từ công cụ đơn giản một mục đích đến hệ thống chuyên gia tinh vi với memory và kiến thức đa domain.

Khi hệ sinh thái BMAD phát triển, thư mục này sẽ trở thành trung tâm cho sự đổi mới cộng đồng, nơi các developer chia sẻ agents giải quyết vấn đề thực tế qua các ngành và domains.

---

## Thông số kỹ thuật

### Kích thước file

- `commit-poet.agent.yaml`: ~4KB (nhỏ gọn, file đơn)
- `toolsmith.agent.yaml`: ~3KB (cộng thư mục sidecar)
- `toolsmith-sidecar/`: ~25KB tổng knowledge base

### Phụ thuộc

- BMAD Core Framework
- Agent compiler (YAML → MD)
- IDE handlers (16+ được hỗ trợ)
- Không cần npm packages bên ngoài

### Hiệu suất

- Loading tức thì cho simple agents
- Expert agents load domain knowledge theo yêu cầu
- Memory appends nhanh (ghi file đơn giản)
- Không cần database hoặc quản lý state phức tạp

---

**Phiên bản tài liệu**: 1.0  
**Cập nhật lần cuối**: 2025-12-04  
**Tác giả**: BMAD Method Analysis Team
