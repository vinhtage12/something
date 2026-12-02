# Table of contents

1. [Phần 1: Giải thích chi tiết về Clean Architecture](#Ph%E1%BA%A7n%201:%20Gi%E1%BA%A3i%20th%C3%ADch%20chi%20ti%E1%BA%BFt%20v%E1%BB%81%20Clean%20Architecture)
	1. [1.1. Clean Architecture là gì?](#1.1.%20Clean%20Architecture%20l%C3%A0%20g%C3%AC?)
	2. [1.2. Nguyên lý cốt lõi: The Dependency Rule](#1.2.%20Nguy%C3%AAn%20l%C3%BD%20c%E1%BB%91t%20l%C3%B5i:%20The%20Dependency%20Rule)
	3. [1.3. Các lớp (layers) trong Clean Architecture](#1.3.%20C%C3%A1c%20l%E1%BB%9Bp%20(layers)%20trong%20Clean%20Architecture)
		1. [1.3.1. Entities (Enterprise Business Rules)](#1.3.1.%20Entities%20(Enterprise%20Business%20Rules))
		2. [1.3.2. Use Cases (Application Business Rules)](#1.3.2.%20Use%20Cases%20(Application%20Business%20Rules))
		3. [1.3.3. Interface Adapters](#1.3.3.%20Interface%20Adapters)
		4. [1.3.4. Frameworks & Drivers (Vòng ngoài cùng)](#1.3.4.%20Frameworks%20&%20Drivers%20(V%C3%B2ng%20ngo%C3%A0i%20c%C3%B9ng))
	4. [1.4. Cấu trúc thư mục điển hình trong Spring Boot Project](#1.4.%20C%E1%BA%A5u%20tr%C3%BAc%20th%C6%B0%20m%E1%BB%A5c%20%C4%91i%E1%BB%83n%20h%C3%ACnh%20trong%20Spring%20Boot%20Project)
	5. [1.5. So sánh với Layered Architecture truyền thống (3-tier)](#1.5.%20So%20s%C3%A1nh%20v%E1%BB%9Bi%20Layered%20Architecture%20truy%E1%BB%81n%20th%E1%BB%91ng%20(3-tier))
	6. [1.6. Các nguyên lý SOLID hỗ trợ Clean Architecture](#1.6.%20C%C3%A1c%20nguy%C3%AAn%20l%C3%BD%20SOLID%20h%E1%BB%97%20tr%E1%BB%A3%20Clean%20Architecture)
	7. [1.7. Lợi ích và Đánh đổi (Trade-offs)](#1.7.%20L%E1%BB%A3i%20%C3%ADch%20v%C3%A0%20%C4%90%C3%A1nh%20%C4%91%E1%BB%95i%20(Trade-offs))
2. [Phần 2: Chiến lược Migrate từ Monolith sang Clean Architecture](#Ph%E1%BA%A7n%202:%20Chi%E1%BA%BFn%20l%C6%B0%E1%BB%A3c%20Migrate%20t%E1%BB%AB%20Monolith%20sang%20Clean%20Architecture)
	1. [2.1. Nguyên tắc chung khi migrate](#2.1.%20Nguy%C3%AAn%20t%E1%BA%AFc%20chung%20khi%20migrate)
	2. [2.2. Quy trình 7 bước](#2.2.%20Quy%20tr%C3%ACnh%207%20b%C6%B0%E1%BB%9Bc)
		1. [Bước 1: Đánh giá hiện trạng (Assessment)](#B%C6%B0%E1%BB%9Bc%201:%20%C4%90%C3%A1nh%20gi%C3%A1%20hi%E1%BB%87n%20tr%E1%BA%A1ng%20(Assessment))
		2. [Bước 2: Thiết lập Test Safety Net](#B%C6%B0%E1%BB%9Bc%202:%20Thi%E1%BA%BFt%20l%E1%BA%ADp%20Test%20Safety%20Net)
		3. [Bước 3: Xác định Bounded Context và chọn module thí điểm (Pilot)](#B%C6%B0%E1%BB%9Bc%203:%20X%C3%A1c%20%C4%91%E1%BB%8Bnh%20Bounded%20Context%20v%C3%A0%20ch%E1%BB%8Dn%20module%20th%C3%AD%20%C4%91i%E1%BB%83m%20(Pilot))
		4. [Bước 4: Xây dựng Domain Layer tách biệt (Extract Domain)](#B%C6%B0%E1%BB%9Bc%204:%20X%C3%A2y%20d%E1%BB%B1ng%20Domain%20Layer%20t%C3%A1ch%20bi%E1%BB%87t%20(Extract%20Domain))
		5. [Bước 5: Xây dựng Application Layer (Use Cases) và định nghĩa Ports](#B%C6%B0%E1%BB%9Bc%205:%20X%C3%A2y%20d%E1%BB%B1ng%20Application%20Layer%20(Use%20Cases)%20v%C3%A0%20%C4%91%E1%BB%8Bnh%20ngh%C4%A9a%20Ports)
		6. [Bước 6: Refactor Controller và Repository thành Adapter](#B%C6%B0%E1%BB%9Bc%206:%20Refactor%20Controller%20v%C3%A0%20Repository%20th%C3%A0nh%20Adapter)
		7. [Bước 7: Dọn dẹp và lặp lại (Cleanup & Iterate)](#B%C6%B0%E1%BB%9Bc%207:%20D%E1%BB%8Dn%20d%E1%BA%B9p%20v%C3%A0%20l%E1%BA%B7p%20l%E1%BA%A1i%20(Cleanup%20&%20Iterate))
	3. [2.3. Timeline tham khảo cho một team 5-6 Backend Engineer](#2.3.%20Timeline%20tham%20kh%E1%BA%A3o%20cho%20m%E1%BB%99t%20team%205-6%20Backend%20Engineer)
	4. [2.4. Công cụ hỗ trợ enforce kiến trúc](#2.4.%20C%C3%B4ng%20c%E1%BB%A5%20h%E1%BB%97%20tr%E1%BB%A3%20enforce%20ki%E1%BA%BFn%20tr%C3%BAc)
	5. [2.5. Rủi ro thường gặp và cách phòng tránh](#2.5.%20R%E1%BB%A7i%20ro%20th%C6%B0%E1%BB%9Dng%20g%E1%BA%B7p%20v%C3%A0%20c%C3%A1ch%20ph%C3%B2ng%20tr%C3%A1nh)
3. [Kết luận](#K%E1%BA%BFt%20lu%E1%BA%ADn)

> Tài liệu này được biên soạn dưới góc nhìn của một Solution Architect với kinh nghiệm triển khai thực tế Clean Architecture trên các hệ thống Backend sử dụng Java Spring Boot. Nội dung gồm 2 phần: (1) Giải thích chi tiết về Clean Architecture, và (2) Chiến lược, các bước cụ thể để migrate một hệ thống Monolith truyền thống sang Clean Architecture.

---

## Phần 1: Giải thích chi tiết về Clean Architecture

### 1.1. Clean Architecture là gì?

Clean Architecture là một mô hình kiến trúc phần mềm được Robert C. Martin (Uncle Bob) giới thiệu năm 2012, nhằm mục tiêu xây dựng hệ thống:

- **Độc lập với Framework**: Kiến trúc không phụ thuộc vào sự tồn tại của một thư viện phần mềm cụ thể (Spring, Hibernate...). Framework chỉ là công cụ, không phải nền tảng thiết kế.
- **Có thể kiểm thử (Testable)**: Business logic có thể test mà không cần UI, Database, Web Server hay bất kỳ thành phần bên ngoài nào.
- **Độc lập với UI**: UI có thể thay đổi dễ dàng mà không ảnh hưởng đến phần còn lại của hệ thống (REST API → GraphQL → gRPC vẫn dùng chung business logic).
- **Độc lập với Database**: Có thể thay Oracle bằng PostgreSQL hoặc MongoDB mà không ảnh hưởng đến business rules.
- **Độc lập với các tác nhân bên ngoài (External Agency)**: Business rules không biết gì về thế giới bên ngoài.

### 1.2. Nguyên lý cốt lõi: The Dependency Rule

Đây là nguyên lý quan trọng nhất, chi phối toàn bộ kiến trúc:

> **Source code dependencies chỉ được phép hướng vào trong (inward)**. Không có thành phần nào ở vòng tròn bên trong (inner circle) được biết bất cứ điều gì về thành phần ở vòng tròn bên ngoài (outer circle).

Điều này có nghĩa là:

- Tên hàm, class, biến, format dữ liệu... được khai báo trong một vòng ngoài **không được** tham chiếu tới bởi code trong vòng trong.
- Nếu một layer bên trong cần gọi tới một chức năng ở layer bên ngoài, ta phải dùng **Dependency Inversion Principle (DIP)** — định nghĩa interface ở layer trong, và implement interface đó ở layer ngoài.

### 1.3. Các lớp (layers) trong Clean Architecture

Mô hình kinh điển gồm 4 vòng tròn đồng tâm, từ trong ra ngoài:

```
┌─────────────────────────────────────────────┐
│           Frameworks & Drivers               │  ← Web, DB, UI, External Devices
│  ┌─────────────────────────────────────────┐ │
│  │      Interface Adapters                  │ │  ← Controllers, Presenters, Gateways
│  │  ┌─────────────────────────────────────┐ │ │
│  │  │      Application Business Rules      │ │ │  ← Use Cases
│  │  │  ┌─────────────────────────────────┐ │ │ │
│  │  │  │   Enterprise Business Rules      │ │ │ │  ← Entities
│  │  │  └─────────────────────────────────┘ │ │ │
│  │  └─────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

#### 1.3.1. Entities (Enterprise Business Rules)

- Là các đối tượng chứa **business rules chung nhất, ổn định nhất** của toàn doanh nghiệp, không phụ thuộc vào bất kỳ ứng dụng cụ thể nào.
- Trong Java: là các POJO (Plain Old Java Object) thuần túy, **không** có annotation của Spring, JPA, Jackson...
- Ví dụ: class `Order`, `Customer`, `Money` chứa các quy tắc như "Order không được có tổng tiền âm", "Customer VIP được giảm giá 10%"...

```java
// domain/entity/Order.java — KHÔNG phụ thuộc framework nào
public class Order {
    private final OrderId id;
    private final CustomerId customerId;
    private final List<OrderLine> lines;
    private OrderStatus status;

    public void confirm() {
        if (lines.isEmpty()) {
            throw new IllegalStateException("Order phải có ít nhất 1 line item");
        }
        this.status = OrderStatus.CONFIRMED;
    }

    public Money totalAmount() {
        return lines.stream()
                .map(OrderLine::subtotal)
                .reduce(Money.ZERO, Money::add);
    }
}
```

#### 1.3.2. Use Cases (Application Business Rules)

- Chứa business logic **đặc thù của ứng dụng**, điều phối luồng dữ liệu ra/vào Entities để đạt được mục tiêu nghiệp vụ cụ thể (VD: "Tạo đơn hàng mới", "Hủy đơn hàng").
- Định nghĩa các **Input Port** (interface mà Controller sẽ gọi) và **Output Port** (interface mà Use Case cần, ví dụ Repository, Gateway — được implement ở layer ngoài).
- Thay đổi ở layer ngoài (UI, DB) không ảnh hưởng tới Use Case. Ngược lại, thay đổi Use Case có thể ảnh hưởng tới layer ngoài — điều này được chấp nhận theo Dependency Rule.

```java
// application/usecase/CreateOrderUseCase.java
public interface CreateOrderUseCase {
    OrderId execute(CreateOrderCommand command);
}

// application/usecase/impl/CreateOrderService.java
public class CreateOrderService implements CreateOrderUseCase {

    private final OrderRepository orderRepository; // Output port (interface)
    private final PaymentGateway paymentGateway;   // Output port (interface)

    public CreateOrderService(OrderRepository orderRepository, PaymentGateway paymentGateway) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }

    @Override
    public OrderId execute(CreateOrderCommand command) {
        Order order = Order.create(command.customerId(), command.lines());
        order.confirm();
        paymentGateway.charge(order.totalAmount(), command.paymentMethod());
        orderRepository.save(order);
        return order.getId();
    }
}
```

#### 1.3.3. Interface Adapters

- Chuyển đổi dữ liệu giữa format thuận tiện cho Use Cases/Entities và format thuận tiện cho các Agency bên ngoài (DB, Web...).
- Gồm: **Controllers** (nhận HTTP request, gọi Use Case), **Presenters/DTO Mappers** (chuyển Entity thành Response DTO), **Repository Implementation** (implement interface Repository đã định nghĩa ở Application layer bằng JPA/MyBatis...), **Gateway Implementation** (gọi API bên thứ 3).

```java
// infrastructure/web/OrderController.java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final CreateOrderUseCase createOrderUseCase;

    public OrderController(CreateOrderUseCase createOrderUseCase) {
        this.createOrderUseCase = createOrderUseCase;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(@RequestBody CreateOrderRequest request) {
        CreateOrderCommand command = OrderRequestMapper.toCommand(request);
        OrderId id = createOrderUseCase.execute(command);
        return ResponseEntity.ok(new OrderResponse(id.value()));
    }
}
```

```java
// infrastructure/persistence/JpaOrderRepository.java — implement Output Port
@Repository
public class JpaOrderRepository implements OrderRepository {

    private final SpringDataOrderRepository jpaRepo; // Spring Data JPA repo
    private final OrderEntityMapper mapper;

    @Override
    public void save(Order order) {
        OrderJpaEntity entity = mapper.toJpaEntity(order);
        jpaRepo.save(entity);
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepo.findById(id.value()).map(mapper::toDomain);
    }
}
```

#### 1.3.4. Frameworks & Drivers (Vòng ngoài cùng)

- Là các chi tiết kỹ thuật: Spring Boot, Spring Web, Spring Data JPA, database driver, message broker client (Kafka, RabbitMQ), external SDK...
- Đây là layer "dễ thay đổi nhất" và có ít business logic nhất. Trong Clean Architecture, ta cố tình đẩy toàn bộ framework code ra rìa ngoài cùng, vì đây là những thứ thay đổi theo thời gian và công nghệ.

### 1.4. Cấu trúc thư mục điển hình trong Spring Boot Project

```
src/main/java/com/company/order/
├── domain/                         # Entities + Domain Services (không phụ thuộc framework)
│   ├── entity/
│   │   ├── Order.java
│   │   └── OrderLine.java
│   ├── valueobject/
│   │   └── Money.java
│   └── exception/
│       └── InvalidOrderException.java
│
├── application/                    # Use Cases + Ports
│   ├── usecase/
│   │   ├── CreateOrderUseCase.java        (interface - Input Port)
│   │   └── impl/CreateOrderService.java
│   ├── port/out/
│   │   ├── OrderRepository.java           (interface - Output Port)
│   │   └── PaymentGateway.java            (interface - Output Port)
│   └── dto/
│       ├── CreateOrderCommand.java
│       └── OrderResult.java
│
├── infrastructure/                 # Adapters - implement chi tiết kỹ thuật
│   ├── web/
│   │   ├── OrderController.java
│   │   └── dto/ (Request/Response DTO)
│   ├── persistence/
│   │   ├── JpaOrderRepository.java        (implement OrderRepository)
│   │   ├── OrderJpaEntity.java            (JPA @Entity)
│   │   └── SpringDataOrderRepository.java (extends JpaRepository)
│   ├── gateway/
│   │   └── StripePaymentGateway.java      (implement PaymentGateway)
│   └── config/
│       └── BeanConfiguration.java         (wiring DI thủ công nếu cần)
│
└── OrderApplication.java           # Spring Boot main class
```

**Lưu ý quan trọng**: `domain/` và phần lớn `application/` **không** có bất kỳ import nào của `org.springframework.*` hay `javax.persistence.*` / `jakarta.persistence.*`. Đây chính là "test" đơn giản nhất để kiểm tra bạn có đang làm đúng Clean Architecture hay không.

### 1.5. So sánh với Layered Architecture truyền thống (3-tier)

|Tiêu chí|Layered Architecture (Controller-Service-Repository)|Clean Architecture|
|---|---|---|
|Hướng phụ thuộc|Controller → Service → Repository → DB (thường là 1 chiều xuống dưới, nhưng Service phụ thuộc trực tiếp vào Repository/JPA)|Luôn hướng vào trong, layer ngoài phụ thuộc layer trong qua interface (DIP)|
|Business logic|Thường lẫn với logic truy xuất DB (Entity JPA = Domain Model)|Tách biệt hoàn toàn, Domain Entity không biết gì về JPA/DB|
|Khả năng test Business Logic|Khó, thường phải mock DB/Spring Context|Dễ, test Use Case bằng Unit Test thuần Java, không cần Spring context|
|Thay đổi Framework/DB|Ảnh hưởng lan rộng vì Entity gắn chặt với JPA|Chỉ ảnh hưởng layer Infrastructure|
|Độ phức tạp ban đầu|Thấp, dễ bắt đầu|Cao hơn, nhiều interface/mapping hơn|
|Phù hợp với|Dự án nhỏ, CRUD đơn giản, MVP|Hệ thống lớn, nhiều business rule phức tạp, cần sống lâu dài|

### 1.6. Các nguyên lý SOLID hỗ trợ Clean Architecture

- **S - Single Responsibility**: Mỗi Use Case chỉ làm một nghiệp vụ, mỗi class chỉ có một lý do để thay đổi.
- **O - Open/Closed**: Thêm Use Case mới không sửa Use Case cũ.
- **L - Liskov Substitution**: Các implementation của Repository/Gateway có thể thay thế cho nhau (VD: `JpaOrderRepository` ↔ `InMemoryOrderRepository` khi test).
- **I - Interface Segregation**: Port nên nhỏ, gọn, chỉ chứa method mà Use Case thực sự cần.
- **D - Dependency Inversion**: Đây là nguyên lý **quan trọng nhất**, là "trái tim" giúp Dependency Rule hoạt động — Use Case định nghĩa interface (Port), Infrastructure implement (Adapter).

### 1.7. Lợi ích và Đánh đổi (Trade-offs)

**Lợi ích:**

- Business logic có thể unit test cực nhanh (không cần Spring context, không cần DB, chạy trong mili-giây).
- Dễ dàng thay đổi công nghệ (đổi DB, đổi Web Framework, thêm gRPC bên cạnh REST) mà không đụng vào business logic.
- Domain model phản ánh đúng ngôn ngữ nghiệp vụ (Ubiquitous Language trong DDD), dễ trao đổi với Business Analyst.
- Giảm rủi ro "framework lock-in" khi Spring Boot phát hành breaking change hoặc cần migrate sang framework khác.

**Đánh đổi:**

- Nhiều class/interface/mapping hơn (Entity, DTO, JPA Entity, Mapper...) → tăng boilerplate code.
- Cần thời gian học và thống nhất convention trong team.
- Với dự án nhỏ/CRUD đơn giản, chi phí thiết kế có thể vượt quá lợi ích mang lại — nên cân nhắc áp dụng có chọn lọc (Pragmatic Clean Architecture), không nhất thiết áp dụng cứng nhắc 100%.

---

## Phần 2: Chiến lược Migrate từ Monolith sang Clean Architecture

### 2.1. Nguyên tắc chung khi migrate

1. **Không "Big Bang Rewrite"**: Viết lại toàn bộ hệ thống từ đầu gần như luôn thất bại (theo kinh nghiệm thực tế và cả bài học kinh điển từ Netscape). Thay vào đó áp dụng chiến lược **Strangler Fig Pattern** — dần dần "bóp nghẹt" code cũ bằng code mới, module theo module.
2. **Migrate theo Bounded Context / Module nghiệp vụ**, không migrate theo layer kỹ thuật. Chọn 1 module ít rủi ro, có ranh giới rõ ràng để làm trước (module "quiz").
3. **Luôn có Test bảo vệ trước khi refactor** (Characterization Test / Golden Master Test) để đảm bảo hành vi không đổi trong quá trình migrate.
4. **Migrate là quá trình liên tục, không phải dự án có điểm kết thúc cố định** — nên đưa vào quy trình phát triển hàng ngày (Boy Scout Rule: mỗi lần sửa code cũ, dọn dẹp thêm một chút).

### 2.2. Quy trình 7 bước

#### Bước 1: Đánh giá hiện trạng (Assessment)

- Vẽ sơ đồ kiến trúc hiện tại, xác định các module nghiệp vụ (domain) đang bị trộn lẫn trong code.
- Xác định "điểm nóng" (hotspot): những class/package thay đổi thường xuyên nhất và có độ phức tạp cao nhất (dùng công cụ như CodeScene, SonarQube để đo cyclomatic complexity + churn rate).
- Liệt kê các dependency chéo giữa các module (thường là nguyên nhân chính khiến monolith khó bảo trì).

#### Bước 2: Thiết lập Test Safety Net

- Viết Integration Test / API Test (dùng `@SpringBootTest`, Testcontainers) bao phủ các luồng nghiệp vụ chính **trước khi** đụng vào code.
- Mục tiêu: đảm bảo khi refactor, nếu hành vi hệ thống thay đổi ngoài ý muốn thì test sẽ báo đỏ ngay.

#### Bước 3: Xác định Bounded Context và chọn module thí điểm (Pilot)

- Áp dụng tư duy Domain-Driven Design để chia hệ thống thành các Bounded Context (VD: Order, Payment, Inventory, Customer).
- Chọn 1 module **có giá trị nghiệp vụ vừa phải, độ phức tạp vừa phải, ít dependency chéo nhất** để làm Pilot — chứng minh giá trị của Clean Architecture cho team và stakeholder trước khi mở rộng.

#### Bước 4: Xây dựng Domain Layer tách biệt (Extract Domain)

- Trong module Pilot, tạo package `domain/` mới, viết lại các Entity dưới dạng POJO thuần Java (loại bỏ annotation JPA/Spring).
- Di chuyển business rules đang nằm rải rác trong Service/Controller cũ vào Entity/Domain Service.
- **Kỹ thuật**: Dùng **Anti-Corruption Layer (ACL)** — một lớp trung gian dịch dữ liệu giữa JPA Entity cũ và Domain Entity mới, để 2 mô hình có thể tồn tại song song trong giai đoạn chuyển tiếp.

```java
// Giai đoạn chuyển tiếp: ACL Mapper giữa JPA Entity cũ và Domain Entity mới
public class OrderAntiCorruptionMapper {
    public static Order toDomain(OrderJpaEntity legacy) {
        return Order.reconstitute(
            new OrderId(legacy.getId()),
            new CustomerId(legacy.getCustomerId()),
            legacy.getLines().stream().map(OrderAntiCorruptionMapper::toDomainLine).toList(),
            OrderStatus.valueOf(legacy.getStatus())
        );
    }
}
```

#### Bước 5: Xây dựng Application Layer (Use Cases) và định nghĩa Ports

- Với mỗi API endpoint / nghiệp vụ của module Pilot, tạo 1 Use Case tương ứng.
- Định nghĩa Output Port (interface Repository, Gateway) dựa trên nhu cầu của Use Case — **không** dựa theo method có sẵn của JPA Repository cũ (tránh leaking chi tiết kỹ thuật ngược vào Application layer).
- Di chuyển logic điều phối (orchestration) từ Service cũ vào Use Case mới.

#### Bước 6: Refactor Controller và Repository thành Adapter

- Controller cũ được sửa lại để gọi Use Case (Input Port) thay vì gọi thẳng Service cũ.
- Tạo class implement Output Port bằng Spring Data JPA hiện có (`JpaOrderRepository implements OrderRepository`).
- **Chạy song song (Parallel Run)** nếu cần với hệ thống rủi ro cao: route một phần traffic (VD: qua Feature Flag) sang luồng Clean Architecture mới, so sánh kết quả với luồng cũ trước khi cutover hoàn toàn.

#### Bước 7: Dọn dẹp và lặp lại (Cleanup & Iterate)

- Sau khi Use Case mới hoạt động ổn định, xóa Service cũ, xóa code trùng lặp, xóa Anti-Corruption Layer nếu không còn cần thiết.
- Đánh giá lại kết quả Pilot (thời gian, số bug phát sinh, cảm nhận team) → rút kinh nghiệm → áp dụng cho module tiếp theo.
- Lặp lại từ Bước 3 cho các Bounded Context còn lại, ưu tiên theo mức độ thay đổi thường xuyên (module nào sửa nhiều nhất thì nên migrate sớm để thu lợi ích nhanh nhất — ROI cao nhất).

### 2.3. Timeline tham khảo cho một team 5-6 Backend Engineer

|Giai đoạn|Thời gian ước tính|Đầu ra|
|---|---|---|
|Assessment + Test Safety Net|2-3 tuần|Sơ đồ kiến trúc, bộ Integration Test bao phủ luồng chính|
|Pilot module (1 Bounded Context)|3-4 tuần|Module mẫu hoàn chỉnh theo Clean Architecture, tài liệu convention|
|Rollout diện rộng|2-4 tháng (tùy số lượng module)|Migrate các module theo độ ưu tiên, thực hiện song song với phát triển tính năng mới|
|Ổn định & Governance|Liên tục|Code review checklist, ArchUnit test để enforce Dependency Rule tự động|

### 2.4. Công cụ hỗ trợ enforce kiến trúc

Để đảm bảo team không "quay lại thói quen cũ" sau khi migrate, nên đưa vào CI/CD:

```java
// Dùng ArchUnit để enforce Dependency Rule tự động trong CI
@AnalyzeClasses(packages = "com.company.order")
public class ArchitectureTest {

    @ArchTest
    static final ArchRule domain_should_not_depend_on_spring =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage(
                "org.springframework..", "jakarta.persistence.."
            );

    @ArchTest
    static final ArchRule application_should_not_depend_on_infrastructure =
        noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat().resideInAPackage("..infrastructure..");
}
```

Đây là cách hiệu quả nhất để biến "convention" thành "constraint" — vi phạm Dependency Rule sẽ khiến build CI fail ngay lập tức, thay vì trông chờ vào code review thủ công.

### 2.5. Rủi ro thường gặp và cách phòng tránh

|Rủi ro|Cách phòng tránh|
|---|---|
|Team cố refactor toàn bộ hệ thống cùng lúc, dự án kéo dài không về đích|Giới hạn phạm vi từng Sprint, luôn migrate theo module nhỏ, có thể release độc lập|
|Domain Entity vẫn bị rò rỉ JPA annotation vì "tiện"|Enforce bằng ArchUnit test trong CI, review chặt ở Pilot phase để làm gương|
|Thiếu test trước khi refactor → phá vỡ hành vi hệ thống|Bắt buộc có Characterization Test trước khi bắt đầu Bước 4|
|Business ngừng đầu tư vì không thấy giá trị ngắn hạn|Chọn Pilot module có thể đo lường được lợi ích cụ thể (VD: giảm thời gian fix bug, tăng tốc độ thêm tính năng) để chứng minh ROI|
|Xung đột giữa 2 mô hình dữ liệu cũ/mới trong giai đoạn chuyển tiếp|Dùng Anti-Corruption Layer, giới hạn thời gian "sống chung" càng ngắn càng tốt|

---

## Kết luận

Clean Architecture không phải là công thức áp dụng máy móc cho mọi dự án, mà là một tập nguyên lý (Dependency Rule, tách biệt Domain khỏi Framework, Dependency Inversion) giúp hệ thống Backend **dễ test, dễ thay đổi, và sống lâu dài**. Việc migrate từ Monolith nên được thực hiện **từng bước, theo Bounded Context, có test bảo vệ, và có công cụ enforce tự động (ArchUnit)** để đảm bảo thành quả migrate không bị "trôi" theo thời gian.