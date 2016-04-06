public class DeleteProduct implements Command {

	private ProductDAO dao;
	private String pageToRedirect;
	private Product product;
	
	public DeleteProduct()
	public void setPageToRedirect(String pageToRedirect)
	public void setProduct(Integer productId)
	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect()

public class GetProduct implements Command {

	private ProductDAO dao;
	private Product product;
	private String pageToRedirect;
	private Integer productId;
	private List<String> productCategories;
	
	public GetProduct()
	public void setProductId(int i)
	public void setPageToRedirect(String page)
	public Product getProduct()
	public List<String> getProductCategories()
	public void setProductCategories(List<String> categoryList)
	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect() 

public class InsertProduct implements Command{

	private Product product;	
	private ProductDAO dao;
	private String pageToRedirect;
	
	public InsertProduct()
	public void setProduct(Product p)
	public void setPageToRedirect(String pageToRedirect)
	@Override
	public void execute() 
	@Override
	public String getPageToRedirect()

public class ListProducts implements Command {

	private ProductDAO dao;
	private List<Product> products;
	private String pageToRedirect;
	
	public ListProducts()
	public List<Product> getProducts()
	public void setProducts(List<Product> products)
	@Override
	public void execute() throws Exception 
	@Override
	public String getPageToRedirect()
	public void setPageToRedirect(String context)

public class NewProduct implements Command {

	private ProductDAO dao;
	private List<String> productCategories;
	private String pageToRedirect;

	public NewProduct()
	public List<String> getProductCategories()
	public void setProductCategories(List<String> productCategories)
	public void setPageToRedirect(String pageToRedirect)
	@Override
	public void execute() throws Exception
	@Override
	public String getPageToRedirect()

public class UpdateProduct implements Command {

	private ProductDAO dao;
	private Product product;
	private String pageToRedirect;
	
	public UpdateProduct()
	public void setProduct(Product product)
	public void setPageToRedirect(String page)
	@Override
	public void execute() throws Exception 
     	   Product oldProduct = dao.getProductById(product.getId());
	@Override
	public String getPageToRedirect() 