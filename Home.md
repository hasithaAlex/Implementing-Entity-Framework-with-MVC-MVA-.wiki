### Install EntityFramework
<pre>PM> Install-Package EntityFramework</pre>

### DBServer
<pre>(localdb)\mssqllocaldb</pre> 

### MODEL/CONTEXT/LOG
<pre>
namespace WebApplication01.Models
{
    public class Albam
    {
        public int AlbamId { get; set; }
        public string Title { get; set; }
        public decimal Price { get; set; }
    }

    public class MusixContext : DbContext
    {
        public MusixContext()
        {
            Database.Log = s => Debug.WriteLine(s);
        }
        public DbSet<Albam> Albams { get; set; }
    }
}
</pre>

### Install Glimpse
<pre>
PM> Install-Package Glimpse.Mvc5
</pre>
<pre>
PM> Install-Package Glimpse.ef6
</pre>

### Update tables according to the Model
<pre>
PM> Enable-Migrations
</pre>

<pre>
PM> Enable-Migrations -EnableAutomaticMigrations -Force
</pre>

<pre>
PM> Update-Database -Force
</pre> 

### View and Save Using EF Methods
<pre>
    [Table(name: "Artist")]
    public class Artist
    {
        public int ArtistID { get; set; }

        [Required]
        [StringLength(100,MinimumLength =2)]
        public string Name { get; set; }
    }
</pre> 

<pre>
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
</pre>


<pre>

</pre>


to active go to [http://domain/glimpse.axd]
