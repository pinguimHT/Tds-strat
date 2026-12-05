-- [ Settings ] --
getgenv().AutoSolvePuzzle = true
getgenv().SellFarms = true
getgenv().AutoChain = true
getgenv().AutoMedic = true
getgenv().SupportCaravan = true
getgenv().AutoDJ = true
getgenv().AutoMercenary = true
getgenv().AutoPickups = true
-- [ End Settings ] --

local TDS = loadstring(game:HttpGet("https://getaether.cc/loader.lua"))()
TDS:Loadout("EvolvedMechaBase", "Trapper", "Gatling Gun", "Medic", "DJ Booth")
TDS:Mode("Frost")
TDS:GameInfo("Lay By", {
    Limitation = true,
    ExplodingEnemies = true,
    HiddenEnemies = true,
    Fog = true,
    Committed = true,
    Quarantine = true
})

TDS:Place("Trapper", 2.506648063659668, 243, 175.69114685058594)
TDS:Ready()

-- [ Wave 2 ] --
TDS:Place("Trapper", -2.5320940017700195, 243, 175.3694610595703)

-- [ Wave 3 ] --
TDS:Place("Trapper", 2.5272998809814453, 243, 167.60000610351562)
TDS:Upgrade(1)

-- [ Wave 4 ] --
TDS:Upgrade(2)
TDS:Upgrade(3)

-- [ Wave 6 ] --
TDS:Upgrade(3)
TDS:SetOption(3, "Trap", "Landmine")

-- [ Wave 8 ] --
TDS:VoteSkip(8)

-- [ Wave 9 ] --
TDS:VoteSkip(9)
TDS:Place("Gatling Gun", -0.26268482208251953, 243, 149.26852416992188)

-- [ Wave 10 ] --
TDS:Upgrade(4)

-- [ Wave 12 ] --
TDS:VoteSkip(12)

-- [ Wave 13 ] --
TDS:Upgrade(4)

-- [ Wave 17 ] --
TDS:Upgrade(4)

-- [ Wave 19 ] --
TDS:Place("EvolvedMechaBase", 5.897271633148193, 243, 151.46546936035156)
TDS:Upgrade(5)

-- [ Wave 20 ] --
TDS:VoteSkip(20)
TDS:Upgrade(5)

-- [ Wave 21 ] --
TDS:Upgrade(5)

-- [ Wave 22 ] --
TDS:VoteSkip(22)
TDS:Ability(5, "Shock Barrier", {pathDistance = 25.56622312993928, pathName = "1"})

-- [ Wave 23 ] --
TDS:Place("DJ Booth", -2.6589083671569824, 243, 156.84622192382812)
TDS:Upgrade(6)
TDS:Upgrade(6)
TDS:Upgrade(6)
TDS:SetOption(6, "Track", "Green")
TDS:Upgrade(5)

-- [ Wave 25 ] --
TDS:Upgrade(4)
TDS:Ability(5, "Shock Barrier", {pathDistance = 16.97430417437285, pathName = "1"})

-- [ Wave 26 ] --
TDS:Upgrade(6)
TDS:Upgrade(6)

-- [ Wave 27 ] --
TDS:Place("EvolvedMechaBase", 3.8033463954925537, 243, 160.25961303710938)
TDS:Upgrade(7)

-- [ Wave 28 ] --
TDS:Upgrade(7)
TDS:Upgrade(7)
TDS:Upgrade(7)
TDS:Ability(7, "Shock Barrier", {pathDistance = 11.525634774174128, pathName = "1"})

-- [ Wave 29 ] --
TDS:Ability(5, "Shock Barrier", {pathDistance = 26.155029322370858, pathName = "1"})
TDS:Upgrade(4)

-- [ Wave 30 ] --
TDS:Upgrade(5)

-- [ Wave 31 ] --
TDS:Upgrade(7)
TDS:SetOption(6, "Track", "Red")

-- [ Wave 32 ] --
TDS:Ability(7, "Shock Barrier", {pathDistance = 45.01405340279991, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 50.631546027009215, pathName = "1"})

-- [ Wave 33 ] --
TDS:SetOption(6, "Track", "Green")
TDS:Upgrade(4)
TDS:Place("EvolvedMechaBase", -4.590451717376709, 243, 163.61605834960938)
TDS:Upgrade(8)
TDS:Upgrade(8)
TDS:Upgrade(8)
TDS:Upgrade(8, 2)

-- [ Wave 34 ] --
TDS:Upgrade(8, 2)

-- [ Wave 35 ] --
TDS:Upgrade(8, 2)
TDS:Ability(8, "Emergency Order", {pathDistance = 56.61204528847014, pathName = "1"})
TDS:Place("Medic", -3.705517292022705, 243, 151.75816345214844)
TDS:Upgrade(9)
TDS:Upgrade(9)
TDS:Upgrade(9)
TDS:Upgrade(9)
TDS:Upgrade(9)
TDS:Place("Medic", -4.418166637420654, 243, 148.82337951660156)
TDS:Upgrade(10)
TDS:Upgrade(10)
TDS:Upgrade(10)
TDS:Upgrade(10)
TDS:Upgrade(10)
TDS:MedicSelect(10, 7)
TDS:Place("Medic", 3.35749888420105, 243, 145.9853973388672)

-- [ Wave 36 ] --
TDS:Upgrade(11)
TDS:Upgrade(11)
TDS:Upgrade(11)
TDS:Upgrade(11)
TDS:Upgrade(11)
TDS:Place("Medic", -3.6002469062805176, 243, 145.89547729492188)
TDS:Upgrade(12)
TDS:Upgrade(12)
TDS:Upgrade(12)
TDS:Upgrade(12)
TDS:Upgrade(12)
TDS:Upgrade(5)
TDS:Ability(8, "Shock Barrier", {pathDistance = 19.95010385511951, pathName = "1"})

-- [ Wave 37 ] --
TDS:Ability(7, "Shock Barrier", {pathDistance = 27.555572560757337, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 38.62156663200454, pathName = "1"})
TDS:Upgrade(7)
TDS:SetOption(6, "Track", "Red")

-- [ Wave 38 ] --
TDS:Ability(8, "Shock Barrier", {pathDistance = 32.784057569487594, pathName = "1"})
TDS:Ability(8, "Emergency Order", {pathDistance = 59.47244262612749, pathName = "1"})
TDS:Ability(7, "Shock Barrier", {pathDistance = 18.055969207941377, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 29.40072630424846, pathName = "1"})
TDS:Ability(8, "Shock Barrier", {pathDistance = 34.6799927293459, pathName = "1"})

-- [ Wave 39 ] --
TDS:Ability(7, "Bliss of Finality")
TDS:Ability(8, "Shock Barrier", {pathDistance = 54.31816100253332, pathName = "1"})

-- [ Wave 40 ] --
TDS:Upgrade(2)
TDS:Upgrade(2)
TDS:Upgrade(2)
TDS:SetOption(2, "Trap", "Bear Traps")
TDS:Upgrade(1)
TDS:Upgrade(1)
TDS:Upgrade(1)
TDS:SetOption(1, "Trap", "Bear Traps")
TDS:Upgrade(3)
TDS:Upgrade(3)
TDS:SetOption(3, "Trap", "Bear Traps")
TDS:Ability(8, "Emergency Order", {pathDistance = 49.928665167634215, pathName = "1"})
TDS:Ability(8, "Shock Barrier", {pathDistance = 29.700286708731507, pathName = "1"})
TDS:Ability(7, "Shock Barrier", {pathDistance = 37.17552192249322, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 25.537353533423996, pathName = "1"})
TDS:Ability(5, "Bliss of Finality")
TDS:Place("Trapper", -3.316366195678711, 242.99998474121094, 208.0203857421875)
TDS:Upgrade(13)
TDS:Upgrade(13)
TDS:Upgrade(13)
TDS:Upgrade(13)
TDS:SetOption(13, "Trap", "Bear Traps")
TDS:Place("Trapper", 3.1481685638427734, 243, 207.73495483398438)
TDS:Upgrade(14)
TDS:Upgrade(14)
TDS:Upgrade(14)
TDS:SetOption(14, "Trap", "Landmine")
TDS:Upgrade(14)
TDS:Ability(8, "Shock Barrier", {pathDistance = 20.292114322826514, pathName = "1"})
TDS:Ability(8, "Shock Barrier", {pathDistance = 31.334442181484494, pathName = "1"})
TDS:Ability(7, "Shock Barrier", {pathDistance = 41.91229249389667, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 35.47152708084632, pathName = "1"})
TDS:Ability(8, "Emergency Order", {pathDistance = 91.70056151987086, pathName = "1"})
TDS:Ability(8, "Shock Barrier", {pathDistance = 69.28124999279035, pathName = "1"})
TDS:Ability(7, "Bliss of Finality")
TDS:Ability(8, "Shock Barrier", {pathDistance = 101.12390136938401, pathName = "1"})
TDS:Ability(7, "Shock Barrier", {pathDistance = 92.86662294293797, pathName = "1"})
TDS:Ability(5, "Shock Barrier", {pathDistance = 108.04096983557696, pathName = "1"})
# Tds-strat
Tds strat
