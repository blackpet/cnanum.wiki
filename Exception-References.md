### MyBatis 로 SQL 실행 시 Invalid column type (부적합한 열이름) 오류 발생



`org.springframework.jdbc.UncategorizedSQLException: Error setting null for parameter #11 with JdbcType OTHER . Try setting a different JdbcType for this parameter or a different jdbcTypeForNull configuration property. Cause: java.sql.SQLException: Invalid column type`

**\#{index}** 파라메터에 잘못된 type 의 값이 지정된 경우에 발생하는 오류로 
흔히 파라메터를 할당하지 않아 NULL 로 적용된 경우에 발생할 수 있습니다.

이때에 해결할 수 있는 방안은

1. 해당 파라메터에 empty value를 할당하여 전달
> box.put("empNo", "");

2. MyBatis SQL 에 jdbcType을 지정
> #{empNo, jdbcType=INTEGER}, #{empName, jdbcType=VARCHAR}

하는 방법이 있습니다.