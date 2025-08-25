# Definition
Service Discovery adalah salah satu pattern dalam arsitektur microservices yang memungkinkan sebuah service menemukan alamat (lokasi/network address) dari service lainnya secara otomatis. Dengan Service Discovery, kita tidak perlu menuliskan alamat IP atau port setiap service secara _hard coded_ pada API-Gateway.
![[Screenshot 2025-07-12 at 19.51.38.png]]

Masalah yang dipecahkan dari Service Discovery adalah untuk memudahkan server menemukan alamat service lainnya. Dalam implementasi microservice yang berjalan di container environment, biasanya setiap service akan berubah secara dinamis. Selain itu Service Discovery juga dapat memberitahu instance mana yang aktif dan tidak sehingga mempermudah API-Gateway untuk meneruskan request ke alamat service yang sedang aktif.

Jika diperhatikan, Service Discovery ini sedikit mirip dengan cara kerja dari DNS. Ketika kita ngetik google.com di internet, request kita bakal diterusin ke DNS buat mencari alamat IP dari google.com. Kemudian browser kita bakal memproses alamat IP dari DNS.

## Setup Service Discovery
Untuk menggunakan service discovery pada aplikasi microservice, kita dapat menggunakan project open-source yaitu Netflix Eureka. Untuk installasi nya bisa menambahkan dependency berikut pada file pom.xml

```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```
Kemudian tambahkan annotation @EnableEurekaServer pada Eureka service.
```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

	public static void main(String[] args) {
	
		SpringApplication.run(EurekaServerApplication.class, args);
	
	}

}
```
Setelah itu kita perlu menambahkan konfigurasi pada file application.properties.
```
spring.application.name=eureka-server

server.port=8761

eureka.client.register-with-eureka=false

eureka.client.fetch-registry=false
```

# Setup Eureka Client pada API Gateway
Setiap request dari client akan masuk ke API Gateway dan akan diteruskan ke berbagai url service. Service Discovery mempermudah API Gateway dalam mencari URL dari service yang dibutuhkan karena setiap URL sudah terdaftar pada Service Discovery. Kita dapat melakukan konfigurasi Eureka pada file application.properties API-Gateway. Load-balancer juga dapat digunakan pada API-Gateway untuk menentukan request akan diteruskan ke salah satu URL dari instance.

```
spring.application.name=api-gateway

server.port=8080

  

# Service Discovery (Eureka) configuration

spring.cloud.discovery.enabled=true

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

eureka.instance.prefer-ip-address=true

  

# Gateway configuration

spring.cloud.gateway.discovery.locator.enabled=true

spring.cloud.gateway.discovery.locator.lower-case-service-id=true
```
Kemudian menambahkan annotation @EnableDiscoveryClient pada service API-Gateway.
```java
@SpringBootApplication
@EnableDiscoveryClient
public class ApiGatewayApplication {
	public static void main(String[] args) {
	
		SpringApplication.run(ApiGatewayApplication.class, args);
	
	}
}
```
# Setup Eureka Client pada Order Service
Untuk menambahkan Eureka pada Order-Service, kita dapat menambahkan dependency berikut pada file pom.xml.
```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```
Agar service dapat terbaca oleh Service Discovery, kita perlu menambahkan annotation berupa @EnableDiscoveryClient
```java
@SpringBootApplication
@EnableDiscoveryClient
@EnableFeignClients
public class OrderApplication {

	public static void main(String[] args) {
	
		SpringApplication.run(OrderApplication.class, args);
	
	}


}
```
Pada Order service kita juga perlu menambahkan konfigurasi Eureka pada file application.properties
```
spring.application.name=order

server.port=8082

  

# Eureka Client Configuration

spring.cloud.discovery.enabled=true

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

eureka.instance.prefer-ip-address=true
```

# Menjalankan Service
Setelah konfigurasi pada API-Gateway dan Order Service telah selesai, kita dapat menjalankan ketiga service tersebut. Kemudian pada alamat http://localhost:8761 kita dapat melihat nama-nama dari service yang telah terdaftar pada Service Discovery.
![[Screenshot 2025-07-12 at 19.44.44.png]]

# Kesimpulan
Service Discovery merupakan sebuah prosess untuk menemukan alamat URL dari service pada arsitektur Microservice. Dengan menggunakan Microservice developer tidak perlu melakukan configurasi manual pada API-Gateway untuk seluruh URL pada setiap service sehingga mempermudah proses komunikasi API-Gateway ke service lainnya.

Untuk implementasi lebih lengkap dapat dilihat pada GitHub repository berikut.