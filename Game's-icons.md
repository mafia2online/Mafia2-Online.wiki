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




`if (GetAsyncKeyState(VK_F6) & 0x1) {`
        `vec3_t pos;`
        `pos = reinterpret_cast<M2::C_Entity*>(M2::C_Game::Get()->GetLocalPed())->GetPosition();`

        `pos.z += 2.0;`

        `M2::Wrappers::lua::Execute("game.sds:ActivateStreamMapLine(\"load_test\")");`
        `M2::Wrappers::lua::Execute("icon = game.entitywrapper:GetEntityByName(\"RTR_POUTA1_00\")");`
        `M2::Wrappers::lua::Execute("icon:Activate()");`
        `M2::Wrappers::lua::Executef("icon:SetPos(Math:newVector(%f, %f, %f))", pos.x, pos.y, pos.z);`
    `}`

    `if (GetAsyncKeyState(VK_F7) & 0x1) {`
        `M2::C_Entity *test = M2::C_WrappersList::Get()->GetEntityByName("RTR_POUTA1_00");`
        `if (test) {`
            `BYTE type = *(BYTE*)(test + 0x1C);`
            `mod_log("type : %x\n", type);`


            `vec3_t pos = test->GetPosition();`
            `mod_log("%, %f, %f\n", pos.x, pos.y, pos.z);`
        `}`
        `else {`
            `mod_log("null ptr\n");`
        `}`
    `}`