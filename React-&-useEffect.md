Hooks is een nieuw onderdeel in React 16.8. useEffect en useState vallen hier weer onder. Ik heb beide gebruikt in mijn code en zal kort toelichten waarvoor. Voor mijn app wilden ik een search effect bouwen, die de value aanpast van mijn api key. Ik heb heel lang gezocht en kwam uiteindelijk toch bij useEffect uit. Met useEffect kun je functies maken die je niet kan doen normaal in je main body component. Hier vallen timers, subscriptions, loggins en andere onder. React heeft zelf een duidelijk uitleg, en op YouTube is er heel veel te vinden over hooks en useEffect.

> **_REACT DOCS:_** Accepts a function that contains imperative, possibly effectful code.
Mutations, subscriptions, timers, logging, and other side effects are not allowed inside the main body of a function component (referred to as React’s render phase). Doing so will lead to confusing bugs and inconsistencies in the UI.
Instead, use useEffect. The function passed to useEffect will run after the render is committed to the screen. Think of effects as an escape hatch from React’s purely functional world into the imperative world.

Maar wat heb ik nou gedaan? Ik heb een functie Albums(), daarin heb ik 2 useStates. useState returns een stateful value en een functie om deze te updaten. Top, want dat kan ik gebruiken om zo mijn api key aan te passen. Dit doe ik doormiddel van de 2de useState. Ik voeg result toe aan mijn api key en koppel de functie setResults aan mijn search input. Dus onchange past hij de value aan van result in mijn api key. Super handig en heel makkelijk ook. Dat is het mooie aan hooks. Ik doe dit ook voor het renderen van mijn data in de return. Dit gaat met de 1e useState.

``` Javascript const Albums = () => {
  const [albums, setAlbums] = useState([]);
  const [result, setResults] = useState("");

  const handleSubmit = (event) => {
    event.preventDefault();
  };

  useEffect(() => {
    fetch(
      `https://ws.audioscrobbler.com/2.0/?method=artist.gettopalbums&artist=${result}&api_key=api_key&format=json`
    )
      .then((res) => res.json())
      .then((json) => {
        let data = json;
        let albumsArray = data.topalbums.album;
        console.log(albumsArray);
        albumsArray.sort((a, b) => b.playcount - a.playcount);
        const size = 3;
        const topThreeAlbums = albumsArray.slice(0, size);
        setAlbums(topThreeAlbums);
      })
      .catch((error) => {
        console.log(error);
      });
  }, [result]);

  return (
    <>
      <form onSubmit={handleSubmit}>
        <div>
          <input
            type="text"
            name="search"
            placeholder="search for artist..."
            onChange={(e) => setResults(e.target.value)}
            value={result}
          />
        </div>
      </form>
      <Link to="/album-info">
        <div className="albumCovers">
          {albums.map((album) => (
            <article key={album.name}>
              <ul>
                <li>
                  <h4>Album:</h4>
                  <h3>{album.name}</h3>

                  <img
                    src={album.image[3]["#text"]}
                    alt={`Cover album of ${album.name}`}
                  />
                  <p>
                    <span>Listeners:</span>
                    <br />
                    {album.playcount.toLocaleString("en-US")}
                  </p>
                </li>
              </ul>
            </article>
          ))}
        </div>
      </Link>
    </>
  );
};```