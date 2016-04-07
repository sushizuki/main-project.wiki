h1. Summary

h1. 1. AddAdditionalsToOrder

h2. 1.1. Class

|Name|Privacy|Description|
|AddAdditionalsToOrder|Public|Class to add the additionals into the order|

h2. 1.2. Attribute

|Name|Type|Privacy|Description|
|order|Order|Private|Attribute referencing to the order which will be added the additionals|
|orderDAO|OrderDAO|Attribute to reference the class orderDAO, which does the persistence into the database|
|pageToRedirect|String|Attribute to get the page that will be redirected|
|additionalIds|String[]|Attribute to get all additionals id|
|receiving|int|Attribute to get the kind of receive the order (Delivery or Collect)|
|payment|Payment|Attribute to reference the payment type (Cash or card)|

h2. 1.3. Methods

h3. 1.3.1. @AddAdditionalsToOrder@

|Privacy|Return|Parameter|Description|
|Public|Instance of AddAdditionalsToOrder|-|Object constructor|

h3. 1.3.2. @setOrder@

|Privacy|Return|Parameter|Description|
|Public|void|Order o|Method to add additionals and extras into the order|

h3. 1.3.3. @setPageToRedirect@

|Privacy|Return|Parameter|Description|
|Public|void|-|Method to set the page which will be redirected after the command|

h3. 1.3.4. @setPayment@

|Privacy|Return|Parameter|Description|	
|Public|void|String type, double total, double change|Method to set the type according to the String (money or card) and the total payment|

	
	public void setAdditionalsIds(String[] ids){
	
	public void setAdditionalsToOrder(){
			for(String s : additionalIds){
					Additional d = this.orderDao.getAdditionalById(Integer.valueOf(s));
	
	public Order getOrder(){
	public void setReceiving(int r){
	public int getReceiving(){
	@Override
	public void execute() throws Exception {
	@Override
	public String getPageToRedirect() {

public class GetAvailableAdditionals implements Command {
	
	private List<Additional> additionals;
	private OrderDAO orderDao;
	private String pageToRedirect;

	public GetAvailableAdditionals() {
	}
	
	public List<Additional> getAdditionals(){
	}

	@Override
	public void execute() throws Exception {
	}

	@Override
	public String getPageToRedirect() {
	}


public class SaveOrder implements Command {
	
	private OrderDAO orderDao;
	private Order order;
	private String pageToRedirect;

	public SaveOrder()
	
	public void setOrder(Order o)

	@Override
	public void execute() throws Exception@Override
	public String getPageToRedirect() {

public class GetOrder implements Command {
	
	private Order order;
	private HttpSession session;
	private String pageToRedirec;

	public GetOrder() 
	public void setSession(HttpSession s)
	public void setPageToRedirect(String p)
	public Order getOrder()
	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect()

public class NewOrder implements Command {
	
	private Order order;
	private ProductDAO productDao;
	private String pageToRedirect;
	private HashMap<Product, Integer> itemsToOrder;
	
	public NewOrder() 
		
	public Order getOrder()
	
	private int[] castProductQuantities(int size, String[] qtds){
		int count = 0;
		int[] array = new int[size];
		for(String n:qtds){
		int i = Integer.parseInt(n);  
		

	@Override
	public void execute() throws Exception {
		
	
	public void setItems(String[] products, String[]qtds){
		int[] quantities = castProductQuantities(products.length, qtds);
		HashMap<Product,Integer> items = new HashMap<Product,Integer>();
		int count = 0;
	    for(String id:products){
	     	Product p = productDao.getProductById(Integer.parseInt(id));
	     	

	private void setItemsToOrder() {
		
	@Override
	public String getPageToRedirect() {
		

public class GetOrderList implements Command {
	
	private List<Order> orderList;
	private OrderDAO orderDao;
	private HttpSession session;
	private String pageToRedirec;

	public GetOrderList() 
	public void setSession(HttpSession s)
	public void setPageToRedirect(String p)
	public List<Order> getOrderList()
	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect()

public class SetClientToOrder implements Command{
	
	private Order order;
	private String pageToRedirect;
	private Client client;
	private UserDAO userDao;

	public SetClientToOrder()
	public void setClient(int id
	public void setClient(User u)
	
	public Order getOrder()
	public void setOrder(Order order)

	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect() 

public class SetCollectTime implements Command {
	
	private Order order;
	private Calendar collectTime;
	private String pageToRedirect;

	public SetCollectTime()
	public void setOrder(Order o)
	public Order getOrder()
	public void setCollectTime(Calendar c)
	public void setCollectTime(String date, String time)
		Calendar c = Calendar.getInstance();
		DateFormat df = new SimpleDateFormat("dd/MM/yyyy HH:mm");
	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect() 

public class SetDeliveryDetails implements Command {
	
	private Order order;
	private Calendar collectTime;
	private String pageToRedirect;
	private Address deliveryAddress;

	public SetDeliveryDetails()
	public void setOrder(Order o)
	public Order getOrder()
	public void setAddress(Address a)
	public void setAddress(String cep, String address, String complement)
	public void setCollectTime(Calendar c)
	public void setCollectTime(String date, String time)
		Calendar c = Calendar.getInstance();
		DateFormat df = new SimpleDateFormat("dd/MM/yyyy HH:mm");

	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect() 