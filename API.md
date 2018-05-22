kFood is not a large plugin, but it still provides an extensive API to interact with the fixed:tm: foodsystem.
When handling stuff related to hunger and / or food on a server using kFood, it is strongly advised to either use this API or the food scoreboard objective, otherwise kFood will probably override your hunger.

All API methods are called from the main plugin (kFood.java) class. You can just import the final jar into your project and get reference to this plugin using bukkit's `kFood foodAPI = JavaPlugin.getPlugin(kFood.class);`

Now you can use the object to perform the following methods:
``` java
    /**
     * Crude (java 8) function to get a string List of the names in an Enum.
     * @param e
     * @return a list from String[] from the names of an Enum.
     */
    public List<String> enumNameList(Class<? extends Enum<?>> e) {
        return Arrays.asList(Arrays.stream(e.getEnumConstants()).map(Enum::name).toArray(String[]::new));
    }
    
    /**
     * Gets the Item's display name safely with behavior based on config.
     * @param i
     * @return the ItemName 
     */
    public String getSafeFoodName (ItemStack i){
    	if(allowCustom){
        	if(i.hasItemMeta()){
        		if(i.getItemMeta().hasDisplayName()){
        			debug("Custom item detected!");
        			if(!i.getItemMeta().getDisplayName().contains(ChatColor.RESET + "")){
        				if(detectAnvil){
        					debug("Is anvil-item!");
        					String anvilName = "a_" + ChatColor.stripColor(i.getItemMeta().getDisplayName());
        					//If a player names an item and its not on our list, we still want to check against the name of the original item name.
        					if(revertAnvil){
        						if(getFoodType(anvilName) == FoodType.NON){
        							String originalName = getOriginalItemName(i);
        							debug("Anvil-item " + anvilName + " wasn't in the list, reverting back to " + originalName + ".");
        							return originalName;
        						}
        					}
    						return anvilName;
        				}
        			}
        			return ChatColor.stripColor(i.getItemMeta().getDisplayName());
        		}
        	}
    	}
    	return craftDisplayName(i);
    }
    
    /**
     * Gets the ItemName of i before it was renamed.
     * @param i
     * @return the original itemName.
     */
    public String getOriginalItemName (ItemStack i){
		ItemStack copy = i;
		ItemMeta copyMeta = copy.getItemMeta();
		copyMeta.setDisplayName("");
		copy.setItemMeta(copyMeta);
		return craftDisplayName(copy);
    }
    
    /*
     * === Food Level ===
     */
    
    /**
     * Updates the player's food level.
     * @param p
     * @return true, if the player's foodLevel or saturation had to be updated.
     */
    public boolean updateFoodLevel(Player p){
    	int foodToUpdate = getFoodLevel(p);
		if(p.getFoodLevel() != foodToUpdate || p.getSaturation() != foodToUpdate){
			p.setFoodLevel(foodToUpdate);
			p.setSaturation(foodToUpdate);
			debug("Updated food and saturation of " + p.getName() + " to " + foodToUpdate);
			return true;
		}
		return false;
    }
    
    /**
     * Sets the food of a player using playerName.
     * @param p
     * @param baseFood
     * @return true, if the player's food level has changed.
     */
    public boolean setFoodLevel (String playerName, int foodLevel){
    	if(foodObjective.getScore(playerName).getScore() != foodLevel){
        	foodObjective.getScore(playerName).setScore(foodLevel);
        	debug(playerName + " now has a food of " + foodLevel + ".");
        	return true;
    	}
    	debug(playerName + " still has a food of " + foodLevel + ".");
    	return false;
    }
    
    /**
     * Sets the food of a player using player.
     * @param p
     * @param baseFood
     * @return true, if the player's food level has changed.
     */
    public boolean setFoodLevel (Player p, int foodLevel){
    	return setFoodLevel(p.getName(), foodLevel);
    }
    
    /***
     * Resets the player's food to 0 to symbolize the default-food using playerName.
     * @param playerName
     * @return true, if the player's food level is changed.
     */
    public boolean resetFoodLevel (String playerName){
    	debug("To symbolize default: " + defaultFood + ",");
    	return setFoodLevel(playerName, 0);
    }
    
    /***
     * Resets the player's food to 0 to symbolize the default-food using player.
     * @param playerName
     * @return true, if the player's food level is changed.
     */
    public boolean resetFoodLevel (Player p){
    	return resetFoodLevel(p.getName());
    }
    
    /**
     * Gets the foodLevel of a player from the scoreboard using playerName.
     * Marks it with 0 to symbolize default-food if no score has been set.
     * @param playerName
     * @return the foodLevel of a player.
     */
    public int getFoodLevel (String playerName){
    	int food = foodObjective.getScore(playerName).getScore();
    	
    	//Since commandBlocks or other plugins may use the scoreboard to alter this at any time, check for faults.
		if(food < 0 || food > 20){
			cm(ChatColor.RED + "ERROR: " + playerName + " has an illigal food of " + food + ", resetting it to 0...");
			resetFoodLevel(playerName);
			food = foodObjective.getScore(playerName).getScore();
		}
		
		//The 0 symbolizes the defaultFood.
		if(food == 0){
			return plugin.defaultFood;
		}
    	return foodObjective.getScore(playerName).getScore();
    }
    
    /**
     * Gets the foodLevel of a player from the scoreboard using player.
     * Marks it with 0 to symbolize default-food if no score has been set.
     * @param p
     * @return the foodLevel of a player.
     */
    public int getFoodLevel (Player p){
    	return getFoodLevel(p.getName());
    }
    
    /*
     * === Giving / Taking Health ===
     */
    
    /**
     * Changes the health of a player with effect based on the config.
     * Damage can be dealt by add negatively.
     * @param p
     * @param healthToAdd
     * @return true, if the player's health has been changed.
     */
    public boolean addHealth (Player p, Double healthToAdd){
    	if(healthToAdd > 0){
    		regenPlayer(p, healthToAdd);
    		return true;
    	}else if(healthToAdd < 0){
    		//-healthToAdd is health to subtract! :)
    		damagePlayer(p, -healthToAdd);
    		return true;
    	}
    	return false;
    }
    
    /**
     * Heals a player with effect based on the config. 
     * @param p
     * @param toHeal
     * @return the ticks Regeneration II is given. <br>
     * 0 if the config doesn't call for potionMechanics.
     */
    public int regenPlayer(Player p, Double toHeal){
    	if(!potionMechanics){
        	Double pHealth = p.getHealth();
        	Double pMaxHealth = p.getAttribute(Attribute.GENERIC_MAX_HEALTH).getValue();
        	//Regeneration I is applied just long enough for a nice effect.
        	if(potionEffects) p.addPotionEffect(new PotionEffect(PotionEffectType.REGENERATION, 20, 0));
        	//Bukkit doesn't want us to go over the maximum, so we won't.
        	if(pHealth + toHeal < pMaxHealth){
        		p.setHealth(pHealth + toHeal);
        		debug("Healed " + p.getName() + " with " + toHeal + " halfhearts.");
        	}else{
        		p.setHealth(pMaxHealth);
        		debug("Healed " + p.getName() + " to maximum health.");
        	}
        	return 0;
    	}else{
    		//Regeneration II heals half a heart approximately 1.25 seconds (25 ticks).
    		int ticksToHeal = (int) Math.ceil(toHeal * 25); 
    		p.addPotionEffect(new PotionEffect(PotionEffectType.REGENERATION, ticksToHeal, 1));
    		debug("Applied Regeneration II to " + p.getName() + " for " + ticksToHeal + " ticks.");
    		return ticksToHeal;
    	}
    }
    
    /**
     * Damages a player with effect based on config.
     * @param p
     * @param damage
     * @return the ticks Poison II is given. <br>
     * 0 if the config doesn't call for potionMechanics
     */
    public int damagePlayer(Player p, Double damage){
		if(!potionMechanics){
			//Poison I is applied just long enough for the awful effect.
	    	if(potionEffects) p.addPotionEffect(new PotionEffect(PotionEffectType.POISON, 20, 0));
	    	//Damage the player.
	    	p.damage(damage);
	    	debug("Applied " + damage + " damage to " + p.getName());
	    	return 0;
		}else{
			//Poison II damages about half a heart every 0.6 seconds (12 ticks). Round it up above, make sure we get the full damage.
			int ticksToPoison = (int) Math.ceil(damage * 12); 
			p.addPotionEffect(new PotionEffect(PotionEffectType.POISON, ticksToPoison, 1));
			debug("Applied Poison II to " + p.getName() + " for " + ticksToPoison + " ticks.");
			return ticksToPoison;
		}
    }
    
    /*
     * === Foods ===
     */
    
    
    /**
     * Gets foodType based on a (safe) ItemName.
     * @param name
     * @return the food type of a certain food.
     */
    public FoodType getFoodType (String name){
    	if(foods.containsKey(name)) return FoodType.CONSUMABLE;
    	if(instantFoods.containsKey(name)) return FoodType.INSTANT;
    	return FoodType.NON;
    }
    
    /**
     * Gets foodType based on an ItemStack.
     * @param i
     * @return the food type of a certain food.
     */
    public FoodType getFoodType (ItemStack i){
    	return getFoodType(getSafeFoodName(i));
    }
    
    /***
     * Gets the worth of a food based on a (safe) ItemName and FoodType.
     * @param name
     * @param type
     * @return the halfHeartsToHeal of a certain food.
     */
    public Double getFoodWorth (String name, FoodType type){
    	if(type == FoodType.CONSUMABLE) return foods.get(name);
    	if(type == FoodType.INSTANT) return instantFoods.get(name);
    	return 0.0;
    }
    
    /***
     * Gets the worth of a food based on an ItemStack and FoodType.
     * @param i
     * @param type
     * @return the halfHeartToHeal of a certain food.
     */
    public Double getFoodWorth (ItemStack i, FoodType type){
    	return getFoodWorth (getSafeFoodName(i), type);
    }
    
    /***
     * Gets the worth of a food based on a (safe) ItemName.
     * @param name
     * @return the halfHeartsToHeal of a certain food.
     */
    public Double getFoodWorth (String name){
    	return getFoodWorth(name, getFoodType(name));
    }
    
    /***
     * Gets the worth of a food based on a ItemStack.
     * @param i
     * @return the halfHeartsToHeal of a certain food.
     */
    public Double getFoodWorth (ItemStack i){
    	return getFoodWorth(getSafeFoodName(i));
    }
    
    /**
     * Check if an item should give back a bowl.
     * @param name The ItemName to check.
     * @return if the food should return a bowl.
     */
    public boolean returnsBowl (String name){
    	for(String returnBowlName : returnBowl){
    		if(name.contains(returnBowlName)) return true;
    	}
    	return false;
    }
    
    /**
     * Check if an item should give back a bowl.
     * @param i The ItemStack to check.
     * @return if the food should return a bowl.
     */
    public boolean returnsBowl (ItemStack i){
    	return returnsBowl(getSafeFoodName(i));
    }
    
    /**
     * Simple function to get a bowl.
     * @return a new simple bowl ItemStack.
     */
    public ItemStack bowl(){
    	return new ItemStack(Material.BOWL);
    }
    
    /**
     * Adds a new food using a (safe) name.<br>
     * <br>
     * If you want to register a new food,
     * it's better to check if getFoodType == FoodType.NON in onEnable()
     * and call {@link #saveFoodsToConfig()},
     * so the food is saved on file and can be edited by the serverowner. <br>
     * <br>
     * If you want to forcefully decide the halfHeartsToHeal or foodType you need to call this function every time in when your plugin is enabled.
     * using appendToConfig = false.
     * @param name
     * @param halfHeartsToHeal
     * @param appendToConfig
     * @return if the operation was successful.
     */
    public boolean addFood (String name, FoodType foodType, Double halfHeartsToHeal){
    	//If the food isn't already here...
    	if(getFoodType(name) == FoodType.NON){
    		if(foodType == FoodType.CONSUMABLE){
    			foods.put(name, halfHeartsToHeal);
    			return true;
    		}
        	if(foodType == FoodType.INSTANT){
        		instantFoods.put(name, halfHeartsToHeal);
        		return true;
        	}
    	}
    	return false;
    }
    
    /**
     * Adds a new food using an ItemStack. <br>
     * <br>
     * If you want to register a new food,
     * it's better to check if getFoodType == FoodType.NON in onEnable()
     * and call {@link #saveFoodsToConfig()},
     * so the food is saved on file and can be edited by the serverowner. <br>
     * <br>
     * If you want to forcefully decide the halfHeartsToHeal you need to call this function every time in when your plugin is enabled.
     * using appendToConfig = false.
     * @param i
     * @param halfHeartsToHeal
     * @param appendToConfig
     * @return if the operation was successful.
     */
    public boolean addFood (ItemStack i, FoodType foodType, Double halfHeartsToHeal){
    	return addFood(getSafeFoodName(i), foodType, halfHeartsToHeal);
    }
    
    /**
     * Sets the value of a food using a (safe) name. <br>
     * <br>
     * If you want this value to stick (save to config), be sure to also call
     * {@link #saveFoodsToConfig()}.
     * @param i
     * @param foodType
     * @param halfHeartsToHeal
     * @return if the operation was successful.
     */
    public boolean setFood (String name, Double halfHeartsToHeal){
    	if(getFoodType(name) == FoodType.CONSUMABLE){
    		foods.replace(name, halfHeartsToHeal);
    		return true;
    	}
    	if(getFoodType(name) == FoodType.INSTANT){
    		instantFoods.replace(name, halfHeartsToHeal);
    		return true;
    	}
    	return false;
    }
    
    /**
     * Sets the value of a food using an ItemStack. <br>
     * <br>
     * If you want this value to stick (save to config), be sure to also call
     * {@link #saveFoodsToConfig()}.
     * @param i
     * @param foodType
     * @param halfHeartsToHeal
     * @return if the operation was successful.
     */
    public boolean setFood (ItemStack i, Double halfHeartsToHeal){
    	return setFood(getSafeFoodName(i), halfHeartsToHeal);
    }
    
}
```