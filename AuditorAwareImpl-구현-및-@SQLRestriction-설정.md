## AuditorAwareImpl 이란?
* 객체 생성시 created_at, created_by, updated_at, updated_by 값이 자동 생성 되도록 설정

사용법: 도메인Application의 https://github.com/import에 "JpaAuditingConfig.class" 추가

![image](https://github.com/user-attachments/assets/adfba9c3-c8b8-4751-adea-d33b91b174bf)


***
## @SQLRestriction("is_deleted IS FALSE") 이란?

* 논리적으로 삭제된 데이터는 자동으로 조회에서 제외되도록 설정
* 쿼리 실행 시 Hibernate가 WHERE is_deleted IS FALSE 조건을 자동 추가함
* ex) SELECT * FROM product WHERE is_deleted IS FALSE

사용법: Entity 클래스위에 @SQLRestriction("is_deleted IS FALSE") 설정

ex) Product 엔티티에 @SQLRestriction("is_deleted IS FALSE") 적용

![image](https://github.com/user-attachments/assets/357d9c29-fd48-403d-acaa-2c6a8604e65e)
