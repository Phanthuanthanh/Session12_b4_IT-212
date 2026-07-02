@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @InjectMocks
    private AccountServiceImpl accountService;

    @Test
    void testRegisterAccount_Success() {
        AccountRequest request = new AccountRequest("Nguyễn Văn A", "0901234567", "a@gmail.com", "123456789012");
        AccountResponse response = accountService.registerAccount(request);
        
        assertNotNull(response);
        assertEquals("PENDING", response.getStatus());
    }

    @Test
    void testRegisterAccount_InvalidCitizenId() {
        // Test logic kiểm tra CCCD không hợp lệ
        // Code mock và verify tại đây...
    }
}