## Repository
<pre>
namespace WebApplication01.Models.Repositories
{
    public class Repository<T> where T : class 
    {

        private MusicStoreDataContext context = new MusicStoreDataContext(); 

        protected DbSet<T> DbSet
        {
            get; set;        
        }

        public Repository()
        {
            DbSet = context.Set<T>();
        }

        public List<T> GetAll()
        {
            return DbSet.ToList();
        }

        public T Get(int id)
        {
            return DbSet.Find(id);
        }

        public void Add(T entity)
        {
            DbSet.Add(entity);
        }

        public void SaveChanges()
        {
            context.SaveChanges();
        }
    }
}
</pre>
### Artist Repository 
<pre>
namespace WebApplication01.Models.Repositories
{
    public class ArtistRepository : Repository<Artist>
    {
        public List<Artist> GetByName(String name)
        {
            return DbSet.Where(a => a.Name.Contains(name)).ToList();         
        }
    }
}
</pre>
### Controller
<pre>
namespace WebApplication01.Controllers
{
    public class ArtistUsingRepoController : Controller
    {
        ArtistRepository repository = new ArtistRepository(); 
        // GET: ArtistUsingRepo
        public ActionResult Index()
        {
            return View(repository.GetAll());
        }

        public ActionResult Create()
        {
            return View();
        }

        [HttpPost()]
        public ActionResult Create(Artist artist)
        {
            if (!ModelState.IsValid)
                return View(artist);

            repository.Add(artist);
            repository.SaveChanges();
            return RedirectToAction("Index");
        }

    }
}
</pre>