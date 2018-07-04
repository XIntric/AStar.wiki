Example: Traversing a grid world with obstacles

Ok, so in this example we will try find the optimal path in a grid environment. Some tiles are obstructed and cannot be walked upon. From one tile you can either go up, down, left or right.

So lets start by defining a coordinate class:



```

class Coordinate
{
	public Coordinate(int x,int y) { X = x; Y = y;}
	
	public int X, Y;
	public override int GetHashCode() => X ^ Y;
	public override bool Equals(object obj)
	{
		var o = obj as Coordinate;
		if (o == null) return false;
		return X == o.X && Y == o.Y;
	}
}
```

Lets define our target position, some obstacle tiles, and a method for calculating an estimated distance to the target:

```
Coordinate Target = new Coordinate(-1, 50);
List<Coordinate> Obstacles = new List<UserQuery.Coordinate>();


int GetDistanceToTarget(Coordinate c)
{
	var xd = c.X - Target.X;
	var yd = c.Y - Target.Y;	
	var dist = xd*xd + yd*yd;
	return dist;
}

```

Now, given a node pointing at a given coordinate, we need to provide the reachable nodes:

```

IEnumerable<XIntric.AStar.Node<Coordinate,int>> ExpandCoordinate(XIntric.AStar.Node<Coordinate,int> p)
{
	var pcoord = p.State;
	
	var coords = new Coordinate[]
	{
		new Coordinate(pcoord.X + 1, pcoord.Y + 0),
		new Coordinate(pcoord.X - 1, pcoord.Y + 0),
		new Coordinate(pcoord.X + 0, pcoord.Y + 1),
		new Coordinate(pcoord.X + 0, pcoord.Y - 1),
	};

	foreach(var coord in coords)
	{
		if (!Obstacles.Any(x=>coord.Equals(x)))
			yield return p.CreateChild(coord,1,GetDistanceToTarget(coord));
	}

}


``` 


Finally, lets make the actual traversing routine:

``

