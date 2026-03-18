# UPosDemo

1. Architectural Pattern: MVVM (Model-View-ViewModel)
The project is structured around the MVVM pattern, which facilitates a clean separation of concerns between the user interface and the underlying data logic.
•
View Layer (activity/, fragment/): Responsible for rendering the UI and observing state changes. The project uses a hybrid UI approach, leveraging Jetpack Compose for modern components while maintaining XML layouts with ViewBinding and DataBinding for established features.
•
ViewModel Layer (viewmodel/): ViewModels (e.g., SaleViewModel) serve as the state holders for the UI. They interact with data managers, process business logic, and expose data via MutableLiveData. They extend a BaseViewModel which provides common functionality like Coroutine scope management and connectivity checks.
•
Model Layer (model/, local/model/): Contains POJOs and Data Classes representing network entities and Room database tables.
2. Tech Stack & Core Libraries
The application leverages a modern Android stack to ensure performance, scalability, and maintainability:
•
Kotlin & Coroutines: The primary language and concurrency framework. Coroutines are used extensively for non-blocking I/O operations (Database and API calls).
•
Reactive Streams (Flow & LiveData):
◦
Flow is utilized in the Data Layer (e.g., SalesDatabase) for streaming results from network calls.
◦
LiveData is used in the Presentation Layer for lifecycle-aware UI updates.
•
Dependency Injection (Dagger Hilt): Centrally managed via @HiltAndroidApp in MyApplication, Hilt simplifies dependency management across the app's components.
•
Local Persistence (Room): A robust abstraction over SQLite, managed through DatabaseManager, providing offline-first capabilities.
•
Networking (Retrofit): Handles REST API communication. The project uses specialized "Database" manager classes (e.g., ProductsDatabase) to encapsulate Retrofit service logic.
•
Jetpack WorkManager: Used for background synchronization tasks, such as the ProductsUpdateWorker which ensures data consistency even when the app is backgrounded.
•
Navigation Component: Orchestrates fragment transitions and type-safe argument passing.
3. Layer Decoupling & Data Strategy
The project maintains a clear boundary between the Presentation and Data layers through a "Manager" abstraction:
Presentation vs. Data Decoupling
The ViewModel acts as a mediator. It does not contain hardcoded API implementations. Instead, it interacts with:
1.
Local Managers (local/manage/): DatabaseManager serves as the entry point for all Room operations, ensuring the ViewModel doesn't need to know the specifics of DAO implementations.
2.
Remote Managers (api/main/manager/): Classes like SalesDatabase and InvoiceDatabase act as high-level repositories. They wrap Retrofit interfaces and return Flow<T>, allowing the ViewModel to collect data within a Coroutine scope without being coupled to HTTP logic.
Offline-First Approach
The data strategy frequently involves a "Local-First" or "Sync" pattern:
•
Data is often written to the API first.
•
Upon success, the local Room database is updated (as seen in SaleViewModel.addInvoiceToApi).
•
This ensures the local cache remains a source of truth for UI rendering, minimizing network latency for the end-user.
4. Summary of Package Responsibility
Package
Responsibility
api/
Retrofit interfaces, API clients, and Remote Data Managers.
local/
Room Database configuration, DAOs, and Entity models.
viewmodel/
UI Logic, State Management, and Coroutine execution.
model/
Shared data structures for both Local and Remote layers.
service/
Background workers and system-level services.
recycler/
Highly modular Adapter and ViewHolder logic for list rendering


1. Database Schema Overview
The system uses a relational Room database with several key entities that drive the POS functionality.
A. Hybrid Inventory: Products vs. Services
YooPOS handles two types of inventory items through distinct entities, allowing for specialized logic for each:
•
ProductModel (Physical Products):
◦
Tracks physical stock via productAmount.
◦
Includes supply chain data: productSupplierId and productBrand.
◦
Supports multiple pricing tiers: productPurchasePrice, productWholeSalePrice, and productSalePrice.
•
CarServiceModel (Services):
◦
Represents non-physical labor or services.
◦
Hybrid Linkage: Uniquely, a service can be linked to a physical product via usedProductId and usedProductAmount, automatically calculating the averageCost based on the materials consumed during the service.
B. Financial Logic: Profit & Cost Tracking
The financial integrity of the system is maintained by capturing price snapshots at the time of entry:
Field
Entity
Purpose
productPurchasePrice
ProductModel
The Cost Price used to calculate the inventory's value and net profit.
productSalePrice
ProductModel
The standard Selling Price offered to customers.
invoiceSales
InvoiceModel
The total revenue for a specific transaction.
averageCost
CarServiceModel
The estimated cost of performing a service (labor + materials).
Net Profit Calculation Flow: The system calculates profit by subtracting the productPurchasePrice (multiplied by quantity sold) from the invoiceSales revenue. Because the purchase price is stored per product, YooPOS can generate "Best Earning Product" reports by comparing margins across the catalog.
2. CRM & Stakeholder Tracking
YooPOS implements a robust CRM system to track interactions with both Customers and Suppliers.
Customer Management (CustomerModel)
•
Debt Tracking: customerDebt tracks credit sales, while customerSpend tracks total lifetime value.
•
Purchase History: Linked via salesCustomerId in the SalesModel. Every transaction is recorded, allowing for "Best Customer" analytics.
Supplier Management (SupplierModel)
•
Linked to products via productSupplierId.
•
Allows the business to track which suppliers provide the most profitable or highest-selling inventory.
3. Data Flow & Synchronization
The system follows a Remote-First, Local-Sync pattern to ensure data integrity across devices while maintaining offline availability.
1.
Transaction Initiation: A sale is processed in the SaleViewModel.
2.
API Command: The SalesDatabase (Remote Manager) sends the transaction to the cloud.
3.
Local Persistence: Upon a successful API response, the InvoiceDao and SalesDao save the record locally.
4.
Inventory Adjustment:
◦
The ProductDao.updateProductQuantity method is invoked to decrement stock.
◦
If a service was sold, the linked product's stock is also adjusted based on usedProductAmount.
5.
CRM Update: CustomerDao.updateCustomerByQuery updates the customer's customerSpend or customerDebt in real-time based on the SaleStatus (SOLD vs. CREDIT).
4. Reporting Entities (Specialized Views)
For high-performance analytics, the system utilizes specialized data classes in local/model/ that aggregate data from the core tables:
•
BestSellingProduct: Aggregates SalesModel data by quantity.
•
BestEarningProduct: Aggregates revenue minus purchase cost.
•
BestCustomer: Ranks customers based on the customerSpend field.


1. Authentication & Multi-Tenant Onboarding
YooPOS employs a multi-tenant architectural approach, allowing a single application to serve diverse business types while maintaining strict data isolation for each merchant (Owner).
A. Multi-Tenant Logic
The multi-tenant system is driven by the OwnerModel and BusinessModel. During onboarding, the system captures specific merchant metadata:
•
Business Identification: Every core entity (Products, Sales, Invoices) includes an owner_id (e.g., productOwnerId, invoiceOwnerId). This ensures that even in a shared database environment (local or remote), data is filtered by the authenticated merchant's unique ID.
•
Business Type Customization: Merchants can define their business profile through EditBusinessActivity. This includes setting the business name, address, and category, which dynamically adjusts the app's behavior (e.g., switching between product-based inventory and service-based tracking like "Car Service").
B. Verification & Security Flow
•
Email Verification: The onboarding process is managed through LoginApiClient and LoginApiDatabase. New users are required to verify their email to activate their account, preventing fraudulent registrations and ensuring a secure communication channel for billing and recovery.
•
Account Persistence: Once verified, account details are stored locally via OwnerDao to allow for offline access, with periodic synchronization to the cloud.
2. Hardware Integration: Barcode & QR Scanning
YooPOS provides a high-performance scanning solution integrated directly into the workflow, utilizing the device's camera as a professional-grade barcode reader.
A. Implementation Stack
•
CameraX API: Used in ScannerActivity to manage the camera lifecycle and provide a real-time preview (PreviewView).
•
Google ML Kit (Barcode Scanning): The core engine responsible for detecting and decoding barcode/QR data from the camera stream.
B. Scanner Management & Logic (ScannerViewModel)
The scanner is designed with context-awareness, functioning differently based on where it's invoked:
1.
Product Discovery (Search/Sale Mode):
◦
The scanner captures a code and immediately queries the local database via db.productDao().getProductsByCode(it.rawValue).
◦
If a match is found, the product ID is returned to the calling activity to automatically add the item to the shopping cart.
2.
Product Registration (Add Mode):
◦
If isFromAddActivity is true, the raw barcode string is returned. This allows the merchant to quickly assign a barcode to a new product without manual typing.
3.
Haptic Feedback:
◦
To enhance the user experience, the system provides physical confirmation of a successful scan using the Vibrator API (with version-specific implementations for Android 12+ VibratorManager vs. older Vibrator services).
C. Data Handling
•
Image Analysis: The ScannerViewModel utilizes an ImageAnalysis use-case with STRATEGY_KEEP_ONLY_LATEST. This ensures the scanner remains responsive and doesn't lag by processing only the most recent frame.
•
Lifecycle Awareness: By binding to LifecycleOwner, the camera automatically releases resources when the activity is paused or destroyed, preventing battery drain and memory leaks.


1. Build & Setup Environment
Prerequisites
•
Android Studio: Hedgehog | 2023.1.1 or newer.
•
JDK: Version 17 (Required for the current Gradle configuration).
•
Gradle: 8.0 or newer.
Step-by-Step Build
1.
Clone/Open Project: Open the root folder in Android Studio.
2.
Sync Gradle: Click File > Sync Project with Gradle Files.
3.
Hilt/Kapt Configuration: The project uses Dagger Hilt and KSP/Kapt. If you encounter build errors related to generated classes, run:
Shell Script
./gradlew clean build
4.
Run: Connect an Android device (Min SDK 25) and click the Run button.
2. Core Dependencies Location
The project structure is modularized to separate logic cleanly:
•
UI Framework: app/build.gradle.kts (Includes Jetpack Compose, Material 3, and Navigation).
•
Networking: api/ package (Retrofit 2.9.0, Gson, RxJava3/Coroutines Flow).
•
Persistence: local/ package (Room 2.6.1).
•
Dependency Injection: com.google.dagger:hilt-android:2.44.
•
ML & Hardware: com.google.mlkit:barcode-scanning and androidx.camera for scanning.
3. Future Migration: From Local to Remote Backend
The architecture of YooPOS is intentionally designed to facilitate a transition from a local-heavy database to a cloud-native REST API.
Strategy: The Repository Pattern Migration
Currently, the ViewModel often interacts directly with DatabaseManager (Room) or UPosApiClient (Retrofit). To fully migrate to a remote backend, follow these steps:


Step 1: Abstract the Data Source Create an interface for your entities. For example, for Products:
Kotlin

interface ProductRepository {
    suspend fun getProducts(): List<ProductModel>
    suspend fun addProduct(product: ProductModel)
}

Step 2: Implement the Remote Repository Create a new implementation that uses your new REST API instead of Room:
Kotlin
class RemoteProductRepository @Inject constructor(
    private val apiService: MyNewApiService 
) : ProductRepository {
    override suspend fun getProducts() = apiService.fetchRemoteProducts()
    // ...
}

Step 3: Swap Dependencies in Hilt Because the project uses Hilt, you can easily swap the implementation in your DI Module without touching the ViewModels:
Kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    abstract fun bindProductRepo(impl: RemoteProductRepository): ProductRepository
}
Key Advantage of the Current Structure
The api/main/manager/ classes (like SalesDatabase.kt) already return Flow<T>. This is significant because:
•
Your UI is already observing reactive streams.
•
Moving to a remote backend only requires changing the emitter inside the Flow, while the collector in the ViewModel remains identical.
4. Configuration Checklist
•
API Base URL: Located in api/main/manager/ files (e.g., SalesDatabase.SALES_BASE_URL). Update this to your staging or production server.
•
Room Database Name: Defined in DatabaseManager.kt as u_pos_database.
•
App Updates: Managed via com.google.android.play:app-update. Ensure you update the package name in build.gradle.kts to match your Play Store entry.
