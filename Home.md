Hello my name is hyunsu choi. from south korea.

jsQuery is java base server side xmlquery processing program.

it is similar Mybatis, velocity xml query. 

but xml query use javascript syntext.

when make xmlquery. all most programmer konw javascript language. so xmlquery parsing syntext use javascript langauge.

<?xml version='1.0' encoding='UTF-8'?>
<xmlquery>

    <selectCommonFindDept>
        <description>Retrieve Department</description>
        <sql>
        SELECT 
                 DEPT_CD 
                ,DECODE(:SYS_LANG, 'CO', DEPT_NM_CO, DEPT_NM_EN ) DEPT_NAME
        FROM 
                TB_COM_DEPT
        WHERE 
                1 = 1
                
                <javascript>          
                <![CDATA[      
                if( SYS_LANG == "CO" && FINDVALUE != "" )
                {
                    " AND DEPT_NM_CO LIKE '%'|| :FINDVALUE || '%' "; 
                }
                else if( FINDVALUE != "" )
                {
                    " AND UPPER(DEPT_NM_EN) LIKE '%'|| UPPER(:FINDVALUE) || '%' "; 
                }              
                ]]>          
                </javascript>
                
        ORDER BY 2
        </sql>
        <connection>JNDI/oracle</connection>
    </selectCommonFindDept>
    
</xmlquery>

