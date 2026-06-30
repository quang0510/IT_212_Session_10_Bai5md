1. Thiết kế luồng
    Đầu vào (Input):

        userId (Long - Optional): Định danh người dùng đang đăng nhập (để truy vấn lịch sử mua hàng).

        productId (Long - Required): Định danh sản phẩm người dùng đang xem hiện tại (Target Product).

        limit (Integer - Optional): Số lượng sản phẩm gợi ý tối đa cần trả về (Mặc định: 6).

    Đầu ra (Output):

        Danh sách đối tượng sản phẩm gợi ý (List<RecommendedProductDTO>), sắp xếp theo điểm số phù hợp (Recommendation Score) từ cao xuống thấp. Mỗi đối tượng gồm: id, name, thumbnailUrl, price, salePrice, score.

    Luồng xử lý bất đồng bộ kết hợp bộ nhớ đệm (Redis Cache) để đảm bảo thời gian phản hồi tối ưu:

    Plaintext
    [Client]             [API Gateway]          [Recommendation Service]      [Redis Cache]       [MySQL DB / AI Model]
    |                       |                           |                       |                        |
    |-- 1. GET Recs ------->|                           |                       |                        |
    |   (userId, productId) |-- 2. Forward ------------>|                       |                        |
    |                       |                           |-- 3. Check Cache ---->|                        |
    |                       |                           |   (Miss / Expired)    |                        |
    |                       |                           |<-- 4. Return Null ----|                        |
    |                       |                           |                                                |
    |                       |                           |-- 5. Fetch History & Current Category -------->|
    |                       |                           |<-- 6. Return Purchase History & Product Details|
    |                       |                           |                                                |
    |                       |                           |-- 7. Compute Recommendation Matrix (Scores) ----|
    |                       |                           |-- 8. Write Results to Cache (TTL 30m) -------->|
    |                       |<-- 9. Return Product List |                       |                        |
    |<-- 10. Render UI -----|                           |                       |                        |

2. Workflow/Mega-Prompt đã sử dụng
    Act as an Expert Lead System Analyst specializing in AI-driven E-commerce Architectures and Enterprise SRS Documentation.

    Transform a raw, ambiguous verbal requirement into a professional, production-ready Software Requirements Specification (SRS) module for the "Smart Product Recommendation Engine" of the Shop AI platform.

    "I want the system to automatically suggest related products when a user is viewing an item, based on their purchase history."

    1. Use Case Description: Write a comprehensive Use Case in standard format (Actors, Pre-conditions, Main Flow, Alternative Flows, Post-conditions).
    2. Functional Requirements (FRs): Detail specific functional needs including cold-start handling (new users with zero purchase history), deleted product handling, and algorithm fallback thresholds.
    3. Preliminary Data Dictionary: Define the structural inputs/outputs and core schema attributes required for this recommendation context.

    Generate a structured Markdown document using clean hierarchies, tables for the Data Dictionary, and rigorous technical formatting. Avoid vague generalizations.

3. Kiểm chứng thực tế
    # SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

    ## MODULE: SMART PRODUCT RECOMMENDATION ENGINE (AI-PRE)

    ---

    ## 1. Use Case Description

    ### 1.1 Use Case Metadata

    | Element | Specification |
    | --- | --- |
    | **Use Case Name** | Generate Smart Product Recommendations |
    | **Actor(s)** | End User (Guest / Authenticated Customer) |
    | **Description** | Processes the active product context and the user's historical interaction profile to compute and deliver a personalized, high-conversion list of related products on the Product Detail Page (PDP). |
    | **Pre-conditions** | - The core product catalog database is online.<br>

    <br>- The target product status is set to `ACTIVE` and `VISIBLE`. |
    | **Post-conditions** | - A prioritized collection of distinct alternative products is rendered to the client interface.<br>

    <br>- The computed recommendation payload is cached with an active TTL (Time-to-Live) configuration. |

    ### 1.2 Main Success Flow (Authenticated User)

    1. The End User navigates to a Product Detail Page (PDP), prompting the Client Application to fire an asynchronous request to the `GET /api/v1/recommendations` endpoint.
    2. The API Gateway extracts and decodes the user's secure context token (`access_token`) to resolve the unique `userId`.
    3. The Recommendation Service intercepts the request and checks the distributed cache layer (Redis Cluster) using a composite key: `recs:user:{userId}:prod:{productId}`.
    4. **Cache Miss occurs:** The system initiates parallel data fetches from the persistent database:
    * Recent purchase history records within a trailing 90-day window.
    * Category, brand affinity scores, and text-embedding vectors for the active `productId`.


    5. The engine executes a hybrid recommendation algorithm, calculating an intersection score combining item-to-item content vectors and user purchase vector trajectories.
    6. The system sanitizes the resulting product vector array by filtering out items already bought by this specific user within the last 14 days to prevent redundant recommendation fatigue.
    7. The system caps the array at the top 6 highest-scoring items, builds the response structure, updates the Redis Cache, and sends a `200 OK` JSON payload.

    ### 1.3 Alternative & Exception Flows

    #### Alternative Flow A: Guest User or Cold-Start Scenario

    1. At Step 2, the system identifies that the user is an unauthenticated Guest or a newly registered account with zero historical purchase vectors.
    2. The engine switches context to a **Contextual Trending Fallback** system.
    3. The system queries the analytics layer to aggregate the top-selling and highest-viewed products belonging strictly to the *same parent category* as the current `productId`.
    4. The system orders these by global velocity score, crops the matrix payload to the default threshold, and skips straight to Step 7 of the Main Flow.

    #### Exception Flow B: Real-time Stock Depletion during Evaluation

    1. At Step 5, while validating the target candidate item matrix array, the system detects that an item's real-time inventory level (`available_stock`) has dropped to 0.
    2. The engine drops the out-of-stock item row from the rendering pool.
    3. The engine dynamically promotes the next available high-scoring candidate from the fallback vector array stack to maintain a full 6-item payload.

    ---

    ## 2. Functional Requirements (FRs)

    ### 2.1 Core Algorithmic Boundaries

    * **FR-PRE-001: Target Self-Isolation**
    The system must explicitly exclude the currently viewed target item (`productId`) from appearing inside its own recommendation array response block under all execution pathways.
    * **FR-PRE-002: Dynamic Deduplication Constraints**
    The processing pipeline must run a downstream deduplication filter before serialization to guarantee that no unique product entity is duplicated within a single layout block instance.
    * **FR-PRE-003: Graceful Timeout Fallback Execution**
    The system must monitor algorithm processing latency. If the AI model scoring mechanism fails to return within a strict time frame ($\ge 120\text{ ms}$), the service must force a fallback to a pre-cached static global hot-seller array. The system must never return an HTTP 500 or block page rendering.

    ### 2.2 Data Integrity & Lifecycle Rules

    * **FR-PRE-004: Soft-Deleted and Visibility Filtering**
    The recommendation engine query bounds must strictly ignore products flagged with soft-delete metrics (`is_deleted = true`) or hidden status states (`is_visible = false`), regardless of their correlation scores.
    * **FR-PRE-005: Out-of-Stock Suppression Threshold**
    An item can only be included in the suggestion array if its database property `stock_quantity` is greater than 0. Pre-order products are excluded unless an explicit override flag `allow_pre_order_recs = true` is active at the system properties level.

    ---

    ## 3. Preliminary Data Dictionary

    ### 3.1 Input Contract Payload (`GET /api/v1/recommendations`)

    | Parameter Name | Data Type | Nullable | Validation Rules / Constraints | Description |
    | --- | --- | --- | --- | --- |
    | `productId` | Long | False | Must exist in `product` catalog table; value must be greater than 0. | The unique identifier of the core product asset the user is actively viewing. |
    | `userId` | Long | True | Resolved implicitly via the incoming Authorization Bearer JWT header context. | The verified account identifier of the customer profile (if authenticated). |
    | `limit` | Integer | True | Minimum value: 1; Maximum value: 20; Default fallback configuration: 6. | The maximum absolute length boundary of the returned suggestion array. |

    ### 3.2 Output Object Attributes (`List<RecommendedProductDTO>`)

    | Field Name | Data Type | Nullable | Formatting / Serialization Rules | Description |
    | --- | --- | --- | --- | --- |
    | `id` | Long | False | Standard unsigned 64-bit BigInt serialization. | The permanent database primary key assigned to the recommended product entity. |
    | `name` | String | False | Max length: 255 characters; text escapes HTML characters to block XSS injections. | The public-facing product name string used for front-end interface header lines. |
    | `price` | BigDecimal | False | Scaled to exactly two decimal fractional places (e.g., `299.00`). | The standard base catalog price of the product asset. |
    | `salePrice` | BigDecimal | True | Returns null value if no promotional campaign state is active. | The active promotional discount sale price line. |
    | `thumbnailUrl` | String | False | Must validate as a secure, fully-qualified absolute HTTPS asset path string. | The storage bucket location string pointing to the thumbnail image file asset. |
    | `score` | Double | False | Precision limited to 4 floating decimals. Bound rule: $0.0000 \le \text{score} \le 1.0000$. | The algorithmic match weight showing the calculated relevance to the consumer profile. |