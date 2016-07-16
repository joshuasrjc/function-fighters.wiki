### straifer.lua
Strafer locks onto the closest enemy, then moves left and right while shooting.
```lua
function update(game, self)

	-- Straife back and forth --
	if game.time % 100 < 50 then
		self.moveRight()
	else
		self.moveLeft()
	end
	
	-- Move forward slowly --
	self.moveForward(0.2)
	
	-- Find the closest enemy and turn toward it, if one exists --
	local enemy = game.findClosestEnemy()
	if enemy ~= nil then
		self.turnToward(enemy)
	end
	
	-- Shoot, if the fighter is facing an enemy --
	if self.isFacingEnemy() then
		self.shoot()
	end
	
end
```
### charger.lua
Charger locks onto the weakest enemy, then rushes toward it.
```lua
function update(game, self)

	-- Find the weakest enemy --
	local enemy = game.findWeakestEnemy()
	if enemy ~= nil then
	
		-- Turn toward it --
		self.turnToward(enemy)
		
		-- Get the distance between self and enemy --
		local distance = game.getDistanceTo(enemy)
		
		-- If the distance is above 100, move forward --
		-- If it's less than 50, move backward --
		if distance > 100 then
			self.moveForward()
		elseif distance < 50 then
			self.moveBackward()
		end
	
		-- If the fighter is facing and enemy, shoot --
		if self.isFacingEnemy() then
			self.shoot()
		end
	end
end
```