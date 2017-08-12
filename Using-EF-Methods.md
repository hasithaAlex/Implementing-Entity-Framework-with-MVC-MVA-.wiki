
### View and Save Using EF Methods
<pre>
namespace WebApplication01.Models
{
    [Table(name: "Artist")]
    public class Artist
    {
        public int ArtistID { get; set; }

        [Required]
        [StringLength(100,MinimumLength =2)]
        public string Name { get; set; }
    }
}
</pre> 



<pre>
namespace WebApplication01.Models
{
    public class MusicStoreDataContext : DbContext
    {
        public DbSet<Artist> Artists { get; set; }
    }
}
</pre>


<pre>
namespace WebApplication01.Controllers
{
    public class ArtistsController : Controller
    {
        MusicStoreDataContext context = new MusicStoreDataContext();
        // GET: Artists
        public ActionResult Index()
        {
            return View(context.Artists.ToList());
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

            context.Artists.Add(artist);
            context.SaveChanges();
            return RedirectToAction("Index");
        }
    }
}
</pre>

