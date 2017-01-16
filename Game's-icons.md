List of available icons : 

* "RTR_MISSIONEND1_00"
* "RTR_POUTA1_00"
* "RTR_PARKING1_00"
* "RTR_ARROW_00"
* "RTR_FI4_00"
* "RTR_BO1_00"
* "RTR_IT1_00"
* "RTR_IR1_00"
* "RTR_CD1_00"

To activate : 

```cpp
    CVector3 *pos;
    CCore::Instance()->GetPlayerManager()->GetLocalPlayer()->GetPosition(pos);
    pos->fZ += 2.0;
    CLua::Execute("game.sds:ActivateStreamMapLine(\"load_test\")");
    CLua::Execute("icon = game.entitywrapper:GetEntityByName(\"RTR_POUTA1_00\")");
    CLua::Execute("icon:Activate()");
    CLua::Executef("icon:SetPos(Math:newVector(%f, %f, %f))", pos->fX, pos->fY, pos->fZ);
```