[TOC]

## 1. ECS框架

### 1.1 实体Entity

```C++
using Entity = std::uint32_t;
const Entity INVALID_ENTITY = 0;

class EntityManager // 实体管理器
{
	Entity next = 1;
	std::set<Entity> alive;

public:
	Entity CreateEntity() // 创建实体
	{
		Entity e = next++;
		alive.insert(e);
		return e;
	}

	void DestrotyEntity(Entity e) // 销毁实体
	{
		alive.erase(e);
	}

	bool IsAlive(Entity e) const // 是否存在某个实体
	{
		return alive.count(e) > 0;
	}
};
```

### 1.2 组件Component

```c++
class IComponentArray // 组件基类
{
public:
	virtual ~IComponentArray() = default;
	virtual void Remove(Entity entity) = 0;
};

template<typename T>
class ComponentArray : public IComponentArray 
{
	std::unordered_map<Entity, T> data;

public:
	void Insert(Entity entity, const T& component) // 插入组件
	{
		data[entity] = component;
	}

	void Remove(Entity entity) override // 移除组件
	{
		data.erase(entity);
	}

	T* Get(Entity entity) // 得到某个实体的组件
	{
		auto it = data.find(entity);

		return it != data.end() ? &it->second : nullptr;
	}

	auto begin() { return data.begin(); }
	auto end() { return data.end(); }

};

class ComponentManager // 组件管理器
{
	std::unordered_map<std::type_index, std::unique_ptr<IComponentArray>> componentArrays;

public:
	template<typename T>
	void AddComponent(Entity entity, const T& component)
	{
		GetArray<T>()->Insert(entity, component);
	}

	template<typename T>
	void RemoveComponent(Entity entity)
	{
		GetArray<T>()->Remove(entity);
	}

	template<typename T>
	T* GetComponent(Entity entity)
	{
		return GetArray<T>()->Get(entity);
	}

	template<typename T>
	ComponentArray<T>* GetArray() // 获得组件
	{
		std::type_index idx(typeid(T));
		if (componentArrays.find(idx) == componentArrays.end())
		{
			componentArrays[idx] = std::make_unique<ComponentArray<T>>();
		}

		return static_cast<ComponentArray<T>*>(componentArrays[idx].get());
	}

	void RemoveAllComponents(Entity entity)
	{
		for (auto& [type, array] : componentArrays)
		{
			array->Remove(entity);
		}
	}
};
```

### 1.3 系统System

```C++
class System // 系统基类
{
public:
	virtual ~System() = default;
	virtual void Update(ComponentManager&, float dt) = 0;
};
```

## 2. 速度位移实践

### 2.1 速度位置结构体

```c++
struct Position
{
	float x, y;
};

struct Velocity
{
	float vx, vy;
};
```

### 2.2 位移系统

```C++
class MovementSystem : public System // 移动系统
{
public:
	void Update(ComponentManager& cm, float dt) override
	{
		auto positions = cm.GetArray<Position>();
		auto velocities = cm.GetArray<Velocity>();

		for (auto it = positions->begin(); it != positions->end(); ++it)
		{
			Entity entity = it->first;
			Position& pos = it->second;
			auto vel = velocities->Get(entity);

			if (vel)
			{
				pos.x += vel->vx * dt;
				pos.y += vel->vy * dt;
			}
		}
	}
};
```

### 2.2 逻辑执行

```C++
int main()
{
	EntityManager em;
	ComponentManager cm;

	Entity e1 = em.CreateEntity();
	Entity e2 = em.CreateEntity();

	cm.AddComponent(e1, Position{ 0, 0 });
	cm.AddComponent(e1, Velocity{ 1, 0 });
	cm.AddComponent(e2, Position{ 10, -10 });
	cm.AddComponent(e2, Velocity{ 0, -1 });

	MovementSystem moveSys;

	int frames = 60;
	float dt = frames > 0 ? 1.0f / frames : 0.0f;

	for (int i = 1; i <= 5; ++i)
	{
		std::cout << "第" << i << "帧: \n";

		moveSys.Update(cm, dt);

		auto positions = cm.GetArray<Position>();
		for (auto it = positions->begin(); it != positions->end(); ++it)
		{
			Entity entity = it->first;
			const Position& pos = it->second;

			std::cout << "Entity " << entity << " Position: (" << pos.x << ", " << pos.y << ")\n";
		}

		std::cout << "----\n";
	}

	cm.RemoveAllComponents(e1);
	cm.RemoveAllComponents(e2);
	em.DestrotyEntity(e1);
	em.DestrotyEntity(e2);
}
```

### 2.3 输出结果

```
第1帧:
Entity 1 Position: (0.0166667, 0)
Entity 2 Position: (10, -10.0167)
----
第2帧:
Entity 1 Position: (0.0333333, 0)
Entity 2 Position: (10, -10.0333)
----
第3帧:
Entity 1 Position: (0.05, 0)
Entity 2 Position: (10, -10.05)
----
第4帧:
Entity 1 Position: (0.0666667, 0)
Entity 2 Position: (10, -10.0667)
----
第5帧:
Entity 1 Position: (0.0833333, 0)
Entity 2 Position: (10, -10.0833)
----
```

## 3. 完整代码

```c++
#include <iostream>
#include <unordered_map>
#include <memory>
#include <typeindex>
#include <set>
#include <cstdint>

#pragma region ECS框架
#pragma region 实体

using Entity = std::uint32_t;
const Entity INVALID_ENTITY = 0;

class EntityManager // 实体管理器
{
	Entity next = 1;
	std::set<Entity> alive;

public:
	Entity CreateEntity() // 创建实体
	{
		Entity e = next++;
		alive.insert(e);
		return e;
	}

	void DestrotyEntity(Entity e) // 销毁实体
	{
		alive.erase(e);
	}

	bool IsAlive(Entity e) const // 是否存在某个实体
	{
		return alive.count(e) > 0;
	}
};

#pragma endregion

#pragma region 组件（片段）

class IComponentArray // 组件基类
{
public:
	virtual ~IComponentArray() = default;
	virtual void Remove(Entity entity) = 0;
};

template<typename T>
class ComponentArray : public IComponentArray 
{
	std::unordered_map<Entity, T> data;

public:
	void Insert(Entity entity, const T& component) // 插入组件
	{
		data[entity] = component;
	}

	void Remove(Entity entity) override // 移除组件
	{
		data.erase(entity);
	}

	T* Get(Entity entity) // 得到某个实体的组件
	{
		auto it = data.find(entity);

		return it != data.end() ? &it->second : nullptr;
	}

	auto begin() { return data.begin(); }
	auto end() { return data.end(); }

};

class ComponentManager // 片段管理器
{
	std::unordered_map<std::type_index, std::unique_ptr<IComponentArray>> componentArrays;

public:
	template<typename T>
	void AddComponent(Entity entity, const T& component)
	{
		GetArray<T>()->Insert(entity, component);
	}

	template<typename T>
	void RemoveComponent(Entity entity)
	{
		GetArray<T>()->Remove(entity);
	}

	template<typename T>
	T* GetComponent(Entity entity)
	{
		return GetArray<T>()->Get(entity);
	}

	template<typename T>
	ComponentArray<T>* GetArray() // 获得组件
	{
		std::type_index idx(typeid(T));
		if (componentArrays.find(idx) == componentArrays.end())
		{
			componentArrays[idx] = std::make_unique<ComponentArray<T>>();
		}

		return static_cast<ComponentArray<T>*>(componentArrays[idx].get());
	}

	void RemoveAllComponents(Entity entity)
	{
		for (auto& [type, array] : componentArrays)
		{
			array->Remove(entity);
		}
	}
};

#pragma endregion

#pragma region 系统（处理器）

class System // 系统基类
{
public:
	virtual ~System() = default;
	virtual void Update(ComponentManager&, float dt) = 0;
};

#pragma endregion

#pragma endregion

struct Position
{
	float x, y;
};

struct Velocity
{
	float vx, vy;
};

class MovementSystem : public System // 移动系统
{
public:
	void Update(ComponentManager& cm, float dt) override
	{
		auto positions = cm.GetArray<Position>();
		auto velocities = cm.GetArray<Velocity>();

		for (auto it = positions->begin(); it != positions->end(); ++it)
		{
			Entity entity = it->first;
			Position& pos = it->second;
			auto vel = velocities->Get(entity);

			if (vel)
			{
				pos.x += vel->vx * dt;
				pos.y += vel->vy * dt;
			}
		}
	}
};

int main()
{
	EntityManager em;
	ComponentManager cm;

	Entity e1 = em.CreateEntity();
	Entity e2 = em.CreateEntity();

	cm.AddComponent(e1, Position{ 0, 0 });
	cm.AddComponent(e1, Velocity{ 1, 0 });
	cm.AddComponent(e2, Position{ 10, -10 });
	cm.AddComponent(e2, Velocity{ 0, -1 });

	MovementSystem moveSys;

	int frames = 60;
	float dt = frames > 0 ? 1.0f / frames : 0.0f;

	for (int i = 1; i <= 5; ++i)
	{
		std::cout << "第" << i << "帧: \n";

		moveSys.Update(cm, dt);

		auto positions = cm.GetArray<Position>();
		for (auto it = positions->begin(); it != positions->end(); ++it)
		{
			Entity entity = it->first;
			const Position& pos = it->second;

			std::cout << "Entity " << entity << " Position: (" << pos.x << ", " << pos.y << ")\n";
		}

		std::cout << "----\n";
	}

	cm.RemoveAllComponents(e1);
	cm.RemoveAllComponents(e2);
	em.DestrotyEntity(e1);
	em.DestrotyEntity(e2);
}
```

