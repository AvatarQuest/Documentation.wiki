`FollowZed.cs` 

To revert to before flickering issue was fixed, replace code in `void Update(){ ... }` with 
```
void Update()
{
    transform.rotation = ZED.rotation;
    transform.position = ZED.position;
}
```

---

`example.cs`