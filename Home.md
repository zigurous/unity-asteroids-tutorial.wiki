## FAQs

- [Nothing happens when bullets collide with asteroids](#nothing-happens-when-bullets-code-with-asteroids)

---

### Nothing happens when bullets collide with asteroids

In the `Asteroid.cs` script, the code is checking when the asteroid collides with a bullet by comparing the tag of the incoming object. If nothing is happening when a bullet collides with an asteroid, it might be that you have forgotten to set the tag of your bullet prefab to `"Bullet"`, or there could simply be a mistake in the name or spelling.

It is also possible that you are comparing the name of the incoming game object rather than the tag, `gameObject.name` vs `gameObject.tag`. It's generally a better practice to use tags over names.

```csharp
private void OnCollisionEnter2D(Collision2D collision)
{
    if (collision.gameObject.CompareTag("Bullet"))
    {
        //...
    }
}
```