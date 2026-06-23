# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

---

# 1. Prompt học tập kiến thức kỹ thuật nâng cao

## Prompt

Bạn là một Senior Java Architect đồng thời là Technical Mentor chuyên đào tạo Spring Boot và Microservices.

Tôi là lập trình viên Java Backend đã quen thuộc với Spring MVC và RestTemplate nhưng chưa từng sử dụng Spring WebFlux WebClient.

Mục tiêu của tôi là hiểu lý thuyết, kiến trúc hoạt động và cách triển khai thực tế WebClient trong môi trường doanh nghiệp.

Hãy trình bày theo các phần sau.

---

## PHẦN 1 - Level-based Explanation

### Level 1 (Beginner)

Giải thích:

* Asynchronous là gì.
* Non-blocking là gì.
* Tại sao WebClient nhanh hơn RestTemplate.

Yêu cầu:

* Không dùng thuật ngữ phức tạp.
* Sử dụng ví dụ thực tế trong cuộc sống.
* Ưu tiên phép ẩn dụ nhà hàng, gọi món ăn, phục vụ bàn.
* Có sơ đồ ASCII minh họa.

---

### Level 2 (Senior Developer)

Giải thích chuyên sâu:

* Reactive Programming
* Event Loop
* Reactor Netty
* Reactive Streams
* Backpressure
* Mono
* Flux
* Scheduler
* Thread Model

Mô tả luồng hoạt động nội bộ khi WebClient gửi request.

Yêu cầu:

* Sử dụng thuật ngữ kỹ thuật chính xác.
* Có sơ đồ kiến trúc ASCII.

---

## PHẦN 2 - Comparative Analysis

Lập bảng so sánh:

### RestTemplate (Blocking)

và

### WebClient (Non-blocking)

Theo các tiêu chí:

* Thread Consumption
* RAM Consumption
* Throughput
* Scalability
* Response Time
* CPU Utilization

Đặc biệt phân tích:

Khi hệ thống nhận:

10.000 request đồng thời

hãy mô tả:

* số lượng thread cần dùng
* mức tiêu thụ RAM tương đối
* khả năng nghẽn hệ thống

Kết luận công nghệ nào phù hợp hơn cho Microservice hiện đại.

---

## PHẦN 3 - Practical Example

Sinh mã nguồn Java Spring Boot hoàn chỉnh.

Tạo class:

```java
DeliveryIntegrationService
```

Sử dụng:

```java
WebClient
```

để gửi thông tin đơn hàng tới API vận chuyển.

Yêu cầu kỹ thuật:

1. POST request JSON.
2. Connection Timeout = 5 giây.
3. Response Timeout = 5 giây.
4. Retry tối đa 3 lần nếu:

   * Timeout
   * Connection Error
   * Network Error
5. Ghi log bằng:

   ```java
   @Slf4j
   ```
6. Log:

   * INFO khi gửi request
   * INFO khi thành công
   * ERROR khi thất bại
7. Ném ngoại lệ tùy chỉnh:

   ```java
   DeliveryIntegrationException
   ```
8. Giải thích từng đoạn code.
9. Tuân thủ chuẩn Production-ready.

---

## PHẦN 4 - Best Practices

Liệt kê:

* 10 Best Practices khi sử dụng WebClient.
* Các lỗi phổ biến.
* Khi nào không nên dùng WebFlux.
* Khi nào nên dùng RestTemplate.
* Khi nào nên dùng WebClient.

---

# 2. Minh chứng phản hồi AI

## PHẦN 1 - Giải thích đa cấp độ

### Level 1 - Beginner

Giả sử bạn đến nhà hàng.

### RestTemplate (Blocking)

```text
Khách gọi món
↓
Đứng chờ đầu bếp nấu
↓
Nhận món
↓
Làm việc tiếp
```

Trong thời gian chờ:

```text
Thread bị giữ lại
```

không làm được việc khác.

---

### WebClient (Non-blocking)

```text
Khách gọi món
↓
Nhận số thứ tự
↓
Đi làm việc khác
↓
Nhà hàng gọi khi món xong
↓
Quay lại nhận món
```

Thread không bị giữ.

---

### Minh họa

```text
RestTemplate

Thread-1
|
|----Waiting 5s----
|
Response


WebClient

Thread-1
|
| Request
|
| Release
|
Doing other tasks
|
Callback
|
Response
```

---

## Level 2 - Senior Developer

### Reactive Streams

WebClient sử dụng:

```text
Project Reactor
```

và:

```text
Reactive Streams Specification
```

---

### Event Loop

Thay vì:

```text
1 Request = 1 Thread
```

WebClient dùng:

```text
N Requests
=
Một nhóm Event Loop Threads
```

---

### Reactor Netty

```text
WebClient
      |
      v
Reactor Netty
      |
      v
Event Loop
      |
      v
Socket Channel
```

---

### Mono

```java
Mono<OrderResponse>
```

Đại diện:

```text
0 hoặc 1 kết quả
```

---

### Flux

```java
Flux<OrderResponse>
```

Đại diện:

```text
0..N kết quả
```

---

### Backpressure

Cho phép consumer xử lý dữ liệu theo khả năng tiếp nhận thay vì bị flood dữ liệu.

---

### Luồng xử lý

```text
Client
  |
  v
WebClient
  |
  v
Reactor Netty
  |
  v
Event Loop
  |
  v
Remote API

Response

Remote API
  |
  v
Event Loop
  |
  v
Mono Publisher
  |
  v
Subscriber
```

---

# PHẦN 2 - Comparative Analysis

| Tiêu chí           | RestTemplate | WebClient    |
| ------------------ | ------------ | ------------ |
| Mô hình            | Blocking     | Non-blocking |
| Thread Usage       | Cao          | Thấp         |
| RAM Usage          | Cao          | Thấp         |
| Throughput         | Trung bình   | Cao          |
| Scalability        | Hạn chế      | Rất cao      |
| CPU Efficiency     | Thấp hơn     | Cao hơn      |
| Concurrent Request | Kém          | Tốt          |

---

## Với 10.000 Request đồng thời

### RestTemplate

```text
10.000 request
≈ 10.000 thread
```

Giả sử:

```text
1 MB / Thread
```

RAM:

```text
≈ 10 GB
```

Nguy cơ:

```text
OutOfMemoryError
Thread Exhaustion
```

---

### WebClient

```text
10.000 request
≈ 10-50 Event Loop Threads
```

RAM thấp hơn rất nhiều.

---

### Kết luận

Đối với:

```text
Microservices
High Throughput
Cloud Native
```

WebClient là lựa chọn phù hợp hơn.

---

# PHẦN 3 - DeliveryIntegrationService

## DeliveryIntegrationException

```java
public class DeliveryIntegrationException
        extends RuntimeException {

    public DeliveryIntegrationException(
            String message,
            Throwable cause) {
        super(message, cause);
    }
}
```

---

## WebClientConfig

```java
import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;

import java.time.Duration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import reactor.netty.http.client.HttpClient;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .option(
                            ChannelOption.CONNECT_TIMEOUT_MILLIS,
                            5000)
                        .responseTimeout(
                            Duration.ofSeconds(5))
                        .doOnConnected(conn ->
                                conn.addHandlerLast(
                                        new ReadTimeoutHandler(5)));

        return WebClient.builder()
                .clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient))
                .build();
    }
}
```

---

## DeliveryIntegrationService

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.time.Duration;

import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;

import reactor.util.retry.Retry;

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public void sendOrder(
            DeliveryOrderRequest request) {

        log.info(
            "Sending order {} to delivery provider",
            request.getOrderId());

        webClient.post()
                .uri(
                    "https://api.delivery.com/orders")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(String.class)

                .retryWhen(
                    Retry.fixedDelay(
                            3,
                            Duration.ofSeconds(1)))

                .doOnSuccess(response ->
                    log.info(
                        "Delivery sync success. orderId={}",
                        request.getOrderId()))

                .doOnError(error ->
                    log.error(
                        "Delivery sync failed. orderId={}",
                        request.getOrderId(),
                        error))

                .onErrorMap(ex ->
                    new DeliveryIntegrationException(
                            "Delivery API failed",
                            ex))

                .block();
    }
}
```

---

# PHẦN 4 - Best Practices

## 10 Best Practices

1. Dùng Connection Pool.
2. Luôn cấu hình Timeout.
3. Luôn Retry hợp lý.
4. Giới hạn số lần Retry.
5. Sử dụng Circuit Breaker.
6. Dùng Reactive End-to-End.
7. Theo dõi Metrics.
8. Log Correlation ID.
9. Không block() trong luồng reactive.
10. Giám sát Event Loop.

---

## Lỗi phổ biến

* Quên Timeout.
* Retry vô hạn.
* Lạm dụng block().
* Memory Leak.
* Không giới hạn kết nối.

---

## Khi không nên dùng WebFlux

* Ứng dụng CRUD nhỏ.
* Team chưa quen Reactive.
* Hệ thống ít tải.

---

## Khi nên dùng RestTemplate

* Legacy Project.
* Hệ thống đơn giản.
* Đồng bộ hóa nội bộ.

---

## Khi nên dùng WebClient

* Microservices.
* API Gateway.
* High Concurrency.
* Cloud Native.
* Streaming Data.

---

# 3. Kết luận

WebClient sử dụng Reactive Programming và Event Loop để xử lý bất đồng bộ, giúp giảm số lượng Thread cần thiết và tăng khả năng mở rộng hệ thống. Trong các hệ thống Microservice hiện đại có lưu lượng lớn, WebClient thường là lựa chọn tối ưu hơn RestTemplate nhờ khả năng Non-blocking, tiết kiệm tài nguyên và hỗ trợ Reactive Streams.
