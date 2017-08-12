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

### Update Database and tables
<pre>
PM> Enable-Migrations
</pre>
<pre>
PM> EnableAutomaticMigrations
</pre>

<pre>
PM> Enable-Migrations -EnableAutomaticMigrations -force
</pre>

<pre>
Update-Database -Force
</pre> 

to active go to [http://domain/glimpse.axd]
