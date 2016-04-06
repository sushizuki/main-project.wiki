public class DoLogin implements Command {
	
	private UserDAO userDao;
	private User user;
	private String email;
	private String password;
	private String pageToRedirect;

	public DoLogin() 
	public User getUser()
	public void setPageToRedirect(String p)
	public void setEmail(String e)
	public void setPassword(String password)
	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect() 
public class CheckUserLogged implements Command {
	
	private User user;
	private HttpSession session;
	private String pageToRedirect;

	public CheckUserLogged() 
	public void setSession(HttpSession s)
	public HttpSession getSession()
	public void setPageToRedirect(String pageToRedirect)
	public User getUser()
	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect() 

public class DoLogout implements Command {
	
	String pageToRedirect;
	HttpSession session;

	public DoLogout() 
	public void setSession(HttpSession s)
	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect() 

